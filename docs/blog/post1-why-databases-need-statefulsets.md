---
title: "Running a Database as a Kubernetes Deployment? Watch Out for This Rolling-Update Trap"
subtitle: "How ReadWriteOnce volumes can stall a database rollout, what StatefulSets actually fix, and what they don't."
tags: ["kubernetes", "devops", "database", "mongodb", "devsecops"]
cover: "./docs/blog/post1-statefulset-cover.jpg"
---

# Running a Database as a Kubernetes Deployment? Watch Out for This Rolling-Update Trap

## The Tempting Shortcut: "Everything is a Deployment"

When you first move an app to Kubernetes, it's tempting to run every workload the same way:

```yaml
apiVersion: apps/v1
kind: Deployment # ⚠️ Works, but has sharp edges for databases
metadata:
  name: mongodb
```

On day one it works fine. You deploy MongoDB, attach a `PersistentVolumeClaim` (PVC), and the backend connects.

Then you ship your first rolling update, say a patch bump from `mongo:9.0.1` to `mongo:9.0.2`.

**Depending on your cluster**, the rollout may stall: the new pod sits in `ContainerCreating` and never becomes ready. This doesn't happen to every MongoDB Deployment. It's a possible failure mode, and it's worth understanding why.

---

## What Can Go Wrong: The Rolling Update vs. the Volume

Deployments were designed for **stateless** workloads. By default they use the `RollingUpdate` strategy (`maxSurge: 25%`, `maxUnavailable: 25%`). With `replicas: 1`, that rounds to **surge 1, unavailable 0**, so Kubernetes **starts the new pod before it terminates the old one**.

Both pods now reference the **same PVC**. What happens next depends on where the new pod gets scheduled.

### Case A: New pod lands on a *different* node

```text
[Node 1] Old Pod: mongodb-7c89f ──(attached)──▶ [PersistentVolume (RWO)]
                                                        ▲
[Node 2] New Pod: mongodb-992ab ──(wants it)───────────┘
  ⚠️ Multi-Attach error for volume "pvc-...":
     Volume is already used by pod(s) mongodb-7c89f
```

`ReadWriteOnce` (RWO) means the volume can be mounted read-write by **a single node**. It does **not** mean a single pod. Block storage like AWS EBS usually only offers RWO, so the attach to Node 2 is refused and the new pod waits.

Because `maxUnavailable` is 0, the **old pod keeps running**. The app usually stays up and the **rollout just hangs** until it times out or someone steps in.

### Case B: New pod lands on the *same* node

RWO allows it, so **both pods can mount the same data directory**. MongoDB protects itself with a lock file in `dbPath`, so the second `mongod` normally refuses to start (`DBPathInUse`) and crash-loops. Storage didn't stop the double mount here; the database did. Not every database is this careful.

> On a single-node cluster like KinD or Minikube, you'll almost always hit Case B, not the Multi-Attach error.

### The simple Deployment fix

If you really want a single-replica Deployment, set:

```yaml
strategy:
  type: Recreate # stop the old pod before starting the new one
```

That avoids the overlap at the cost of a short outage on every update. For many hobby projects, that's a perfectly fine trade-off.

---

## Why I Chose a `StatefulSet` Instead

For stateful workloads like MongoDB, PostgreSQL, or Redis, the Kubernetes primitive designed for the job is the **`StatefulSet`**. (Production teams often go further and use a database **Operator** or a managed database.)

Here's the MongoDB StatefulSet from [DealVault](https://github.com/Sulakshana29/deal-aggregator):

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
  namespace: deal-aggregator
spec:
  serviceName: mongodb # Links to the headless service
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999 # Non-root mongodb user
        fsGroup: 999
      containers:
        - name: mongodb
          image: mongo:9.0.2
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: data
              mountPath: /data/db
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

---

## What a StatefulSet Actually Gives You

### 1. Stable Identity
Pods get ordered, sticky names: `mongodb-0`, `mongodb-1`, and so on. When `mongodb-0` is recreated, it comes back as `mongodb-0` with the same DNS name and the same claim.

### 2. Ordered Rollouts by Default
With the default `RollingUpdate` strategy, a StatefulSet updates **one pod at a time, in reverse ordinal order**. It **deletes** a pod and waits for it to terminate before creating its replacement with the same ordinal. Two copies of `mongodb-0` never overlap, which removes the rolling-update collision described above.

Two caveats:
- **Flushing data is MongoDB's job, not Kubernetes'.** Kubernetes sends `SIGTERM` and waits `terminationGracePeriodSeconds` (30s by default). If the database can't shut down cleanly in that window, it gets `SIGKILL`.
- **With `replicas: 1`, every update means a short outage.** Ordering prevents collisions. It doesn't give you zero downtime.

### 3. Per-Pod Storage with `volumeClaimTemplates`
Each pod gets its own PVC (`data-mongodb-0`), created from the template and **tied to that ordinal**. When the pod is recreated, it reattaches to the same claim.

Where that pod can run still depends on your storage:
- **Network block storage** (e.g., EBS) can follow the pod to another node, but often only **within the same availability zone**.
- **Local storage** (like KinD's `local-path` provisioner) pins the pod to the node where the volume lives.

Also, PVCs are **kept by default** when you delete or scale down a StatefulSet. That's good for safety, but you have to clean them up yourself.

---

## The Headless Service (`clusterIP: None`)

A StatefulSet needs a governing **headless Service** to give each pod its own DNS record:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongodb
  namespace: deal-aggregator
spec:
  clusterIP: None # 👈 Headless: no virtual IP
  selector:
    app: mongodb
  ports:
    - port: 27017
      targetPort: 27017
```

Without a virtual IP, DNS returns the pod IPs directly:
- `mongodb-0.mongodb.deal-aggregator.svc.cluster.local` → always **that specific pod**.
- `mongodb` → the IPs of **all ready pods** behind the service. That's fine with one replica, but in a replica set, clients should use the per-pod names.

---

## What a StatefulSet Does **NOT** Do

A StatefulSet is a building block, not a database platform. It doesn't give you:

- ❌ **Zero downtime.** For that you need multiple replicas (a MongoDB replica set) plus a `PodDisruptionBudget`.
- ❌ **Replication or failover.** MongoDB has to be set up as a replica set. Kubernetes won't do that for you.
- ❌ **Backups.** A PVC is not a backup. You still need snapshots or `mongodump`, and a tested restore procedure.
- ❌ **Safe major-version upgrades.** MongoDB needs step-by-step upgrades and `featureCompatibilityVersion` changes, whatever controller runs it.
- ❌ **Correct storage.** StorageClass, reclaim policy, zone placement, and capacity are still your responsibility.

---

## The Verdict

| Aspect | Deployment | StatefulSet |
| :--- | :--- | :--- |
| **Designed for** | Stateless APIs, frontends | Databases, queues, stateful apps |
| **Pod naming** | Random hashes (`app-7f89d-xk`) | Stable ordinals (`mongodb-0`) |
| **Default update** | Surge: new pod before old one stops | Ordered: old pod removed, then replaced |
| **Storage** | One shared PVC across all pods | One PVC per pod via `volumeClaimTemplates` |
| **DNS** | Service virtual IP | Per-pod DNS via headless Service |
| **HA / backups** | Not provided | Not provided either: your job |

**Bottom line:** A single-replica Deployment with a shared RWO volume **can** stall or crash-loop during a rolling update, depending on scheduling and storage. A `StatefulSet` with `volumeClaimTemplates` and a headless Service gives your database stable identity, ordered rollouts, and per-pod storage. Data safety still comes from proper storage configuration, replication, and **tested backups and recovery**.

---

*This architecture was implemented and verified as part of [DealVault](https://github.com/Sulakshana29/deal-aggregator), an open-source DevSecOps portfolio project with automated CI testing on Kubernetes (KinD).*
