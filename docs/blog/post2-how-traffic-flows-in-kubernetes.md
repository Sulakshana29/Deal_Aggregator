---
title: "From Browser Click to MongoDB Query: How Traffic Actually Flows Inside a Kubernetes Cluster"
subtitle: "Node IPs, Pod IPs, ClusterIPs, DNS, kube-proxy, and why my database Service has no IP at all."
tags: ["kubernetes", "networking", "devops", "dns", "devsecops"]
---

# From Browser Click to MongoDB Query: How Traffic Actually Flows Inside a Kubernetes Cluster

## The Question That Started This

When I deployed [DealVault](https://github.com/Sulakshana29/deal-aggregator) to Kubernetes, everything just worked. I opened the browser, deals showed up, and the scraper filled the database every 12 hours.

Then I asked myself: **how did the request actually get there?**

- My browser has no idea what a "pod" is. How did it reach one?
- Who gave each pod an IP address?
- Why can nginx call `http://backend:5000` when no machine is called `backend`?
- And why does my `mongodb` Service say `clusterIP: None`? Isn't a Service supposed to *have* an IP?

This post follows a single request, a user loading the deals page, all the way from the browser to MongoDB and back. I use the real manifests from the project.

---

## The Architecture at a Glance

```text
                         ┌────────────────────── Kubernetes cluster (namespace: deal-aggregator) ──────────────────────┐
                         │                                                                                              │
 ┌─────────┐  NodePort   │  ┌──────────────────────┐  ClusterIP  ┌──────────────────────┐  Headless  ┌───────────────┐  │
 │ Browser │────30080───▶│  │ frontend (nginx)     │────────────▶│ backend (Node.js)    │───────────▶│ mongodb-0     │  │
 └─────────┘             │  │ Deployment, 1 pod    │   :5000     │ Deployment, 2 pods   │   :27017   │ StatefulSet   │  │
                         │  │ Service: ClusterIP   │             │ Service: ClusterIP   │            │ clusterIP:None│  │
                         │  │ (NodePort in local)  │             └──────────────────────┘            └───────▲───────┘  │
                         │  └──────────────────────┘                                                         │          │
                         │                                         ┌──────────────────────┐                  │          │
                         │                                         │ scraper (CronJob)    │──────────────────┘          │
                         │                                         │ every 12h            │──▶ internet :443            │
                         │                                         └──────────────────────┘                             │
                         └──────────────────────────────────────────────────────────────────────────────────────────────┘
```

Three Services, three different "types" of networking:

| Component | Service name | Service type | Who talks to it |
| :--- | :--- | :--- | :--- |
| Frontend (nginx) | `deal-aggregator-frontend` | `ClusterIP` (patched to `NodePort` locally) | The browser |
| Backend (Node.js API) | `backend` | `ClusterIP` | nginx |
| MongoDB | `mongodb` | **Headless** (`clusterIP: None`) | Backend, scraper |

Before following the request, we need to know what IP addresses exist in a cluster.

---

## Part 1: The Three Kinds of IP Addresses

This was the part that confused me most. A cluster has **three separate address ranges**, and each one is handed out by a different component.

### 1. Node IPs: given by your infrastructure

A node is a machine (VM, cloud instance, or a Docker container in Minikube/KinD). Its IP comes from **outside Kubernetes**: your cloud VPC, your router's DHCP, or the Docker network Minikube creates.

```bash
kubectl get nodes -o wide
# NAME       STATUS   INTERNAL-IP    ...
# minikube   Ready    192.168.49.2   ...
```

This is the only IP in this post that is "real" from the outside world's point of view (at least on your local network).

### 2. Pod IPs: given by the CNI plugin

Every pod gets **its own IP address**. Not per container, per pod: containers in the same pod share one network namespace and talk over `localhost`.

Who assigns it?

1. The cluster is configured with a **Pod CIDR**, for example `10.244.0.0/16`.
2. Each node is given a slice of it, for example `10.244.0.0/24` for node 1.
3. When the kubelet starts a pod, it calls the **CNI plugin** (Calico in my local setup: `minikube start --cni=calico`).
4. The CNI's IPAM picks a free address from that node's slice, creates a virtual network interface (a `veth` pair) inside the pod, and sets up routes so other pods can reach it.

```bash
kubectl get pods -n deal-aggregator -o wide
# NAME                        READY   IP             NODE
# frontend-6d9c...            1/1     10.244.0.12    minikube
# backend-7f4b...-abcde       1/1     10.244.0.13    minikube
# backend-7f4b...-fghij       1/1     10.244.0.14    minikube
# mongodb-0                   1/1     10.244.0.15    minikube
```

> The exact ranges depend on your cluster and CNI. The numbers here are examples.

The Kubernetes networking model has one simple rule: **every pod can reach every other pod's IP directly, with no NAT**, even across nodes. The CNI is responsible for making that true.

**The catch:** Pod IPs are **temporary**. Delete a backend pod and its replacement gets a new IP. You should never hard-code a pod IP. That's the problem Services solve.

### 3. Service ClusterIPs: given by the API server

When you create a normal Service, the **API server** assigns it a **virtual IP** from a separate range, the Service CIDR (commonly `10.96.0.0/12`).

```bash
kubectl get svc -n deal-aggregator
# NAME                       TYPE        CLUSTER-IP      PORT(S)
# backend                    ClusterIP   10.96.142.7     5000/TCP
# deal-aggregator-frontend   NodePort    10.96.33.201    80:30080/TCP
# mongodb                    ClusterIP   None            27017/TCP
```

Three things to notice:

- A ClusterIP is **stable**. It lives as long as the Service object, no matter how many times pods are recreated.
- A ClusterIP is **virtual**. No network interface owns `10.96.142.7`. You can't `ping` it (no ICMP response), but TCP to the right port works. More on how in Part 3.
- `mongodb` shows `None`. That's the headless Service. Hold that thought.

### Summary

| IP type | Example | Assigned by | Lifetime |
| :--- | :--- | :--- | :--- |
| Node IP | `192.168.49.2` | Infrastructure (cloud, DHCP, Docker) | As long as the node |
| Pod IP | `10.244.0.13` | CNI plugin (Calico, Cilium, kindnet...) | As long as the pod |
| ClusterIP | `10.96.142.7` | Kubernetes API server | As long as the Service |

---

## Part 2: The Browser Loads the Page

### Step 1: Browser → Node → Frontend pod

In the base manifests, the frontend Service is a plain `ClusterIP`, which is **only reachable inside the cluster**. How you expose it is an environment decision, so the local overlay patches it to a `NodePort`:

```yaml
# k8s/overlays/local/frontend-nodeport.yaml
spec:
  type: NodePort
  ports:
    - name: http
      port: 80          # the Service's port on its ClusterIP
      targetPort: 8080  # the container port (nginx-unprivileged)
      nodePort: 30080   # opened on EVERY node
```

Three ports, three meanings. This trips up a lot of people:

- `nodePort: 30080` → the port opened on **every node's IP** (range 30000–32767).
- `port: 80` → the port on the Service's **ClusterIP**, used by things inside the cluster.
- `targetPort: 8080` → the port the **container** actually listens on.

So the first hop looks like this:

```text
Browser ──▶ 192.168.49.2:30080 (node IP + nodePort)
              │  kube-proxy rule on the node rewrites the destination (DNAT)
              ▼
           10.244.0.12:8080 (frontend pod IP + targetPort)
```

> **Windows/macOS + Minikube (Docker driver):** the node IP lives inside Docker's network and usually isn't reachable from your host. That's why the overlay says to run `minikube service deal-aggregator-frontend -n deal-aggregator`. It opens a tunnel and gives you a `127.0.0.1:<port>` URL that forwards to the NodePort. In CI (KinD) we use `kubectl port-forward` for the same reason.

nginx answers with `index.html` and the JavaScript bundle. **This is where many people's mental model goes wrong.**

### Step 2: The JavaScript runs in the browser, not in the cluster

Once the bundle downloads, the React app runs **on the user's machine**. When it needs deals, it calls the API:

```js
// frontend/src/api.js
const API_BASE = '/api';
```

That's a **relative** URL. The browser sends it back to the same origin it loaded the page from, so `/api/deals?page=1` goes to the same `host:30080` (or tunnel URL).

Why not call `http://backend:5000` directly? Because **the browser can't resolve `backend`**. That name only exists in the cluster's internal DNS. The backend Service is a `ClusterIP`, which has no route from the outside world, and that's on purpose: the API is never exposed directly.

The CSP header in `nginx.conf` even enforces this: `connect-src 'self'` means the page may only make API calls to its own origin.

### Step 3: nginx proxies `/api/` to the backend

nginx is the only door into the cluster. It serves static files, and for `/api/` it acts as a **reverse proxy**:

```nginx
# frontend/nginx.conf
location /api/ {
    proxy_pass http://backend:5000/;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Now the request is **inside** the cluster, and `backend` is a name nginx can resolve. Let's see how.

---

## Part 3: How `backend` Becomes an IP (DNS + kube-proxy)

### DNS: CoreDNS turns names into IPs

Every cluster runs **CoreDNS**, which itself sits behind a Service (usually `kube-dns` at something like `10.96.0.10`). When the kubelet creates a pod, it writes the pod's `/etc/resolv.conf`:

```text
nameserver 10.96.0.10
search deal-aggregator.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

The `search` line is the magic. When nginx looks up `backend`, the resolver tries `backend.deal-aggregator.svc.cluster.local` first, and CoreDNS answers:

```text
backend.deal-aggregator.svc.cluster.local → 10.96.142.7   (the ClusterIP)
```

Every Service gets a name in the form `<service>.<namespace>.svc.cluster.local`. Inside the same namespace, the short name `backend` is enough.

> This is why the NetworkPolicy file has an `allow-dns-egress` rule. With `default-deny-all` in place, pods couldn't even reach CoreDNS on port 53, and every service name would stop resolving.

### kube-proxy: making a virtual IP work

nginx now opens a TCP connection to `10.96.142.7:5000`. But no machine owns that IP. So who answers?

**kube-proxy** runs on every node. It watches Services and their **EndpointSlices** (the list of *ready* pod IPs behind each Service) and programs the node's kernel (iptables or IPVS) with rules like:

```text
If destination is 10.96.142.7:5000:
    50% chance → rewrite to 10.244.0.13:5000   (backend pod A)
    50% chance → rewrite to 10.244.0.14:5000   (backend pod B)
```

The packet leaves nginx addressed to the ClusterIP, and the kernel rewrites it to a real pod IP before it ever hits the wire. That's **load balancing for free**, and it's why the backend runs `replicas: 2`.

```text
nginx pod ──▶ 10.96.142.7:5000 ──(kube-proxy DNAT)──▶ 10.244.0.14:5000 (backend pod B)
```

Note that the choice is made **per TCP connection**, not per HTTP request. Since this nginx config doesn't keep upstream connections alive, each proxied request opens a new connection and gets balanced on its own.

### Readiness decides who gets traffic

The backend has a readiness probe on `/ready`, which only returns `200` when MongoDB is reachable:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: http
```

A pod that fails readiness is **removed from the EndpointSlice**, so kube-proxy stops sending it traffic. The ClusterIP stays the same, nginx doesn't notice anything, and users never hit a backend that can't talk to the database.

### Why the stable ClusterIP matters for nginx

There's a subtle detail here. When `proxy_pass` uses a plain hostname, **nginx resolves it once at startup** and caches the IP until it reloads.

With a ClusterIP Service, that's fine: the IP never changes, even when backend pods are replaced. If `backend` were headless (returning pod IPs directly), nginx would keep sending traffic to dead pod IPs after the first rollout. That's a good preview of the trade-off in the next part.

---

## Part 4: Backend → MongoDB, and the Headless Service

The backend connects using this URI:

```text
mongodb://<user>:<pass>@mongodb:27017/deal-aggregator?authSource=admin
```

Same pattern as before: the hostname `mongodb` is a Service name. But this Service looks different:

```yaml
# k8s/base/mongodb/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: mongodb
  namespace: deal-aggregator
spec:
  clusterIP: None   # 👈 headless
  selector:
    app: mongodb
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
```

### What "headless" actually means

`clusterIP: None` tells Kubernetes: **don't allocate a virtual IP, and don't create kube-proxy rules.** The Service still exists, still selects pods, and still has EndpointSlices. It just behaves differently in DNS.

Compare what CoreDNS returns:

```text
# Normal ClusterIP Service
backend.deal-aggregator.svc.cluster.local   → 10.96.142.7        (one virtual IP)

# Headless Service
mongodb.deal-aggregator.svc.cluster.local   → 10.244.0.15        (the pod IP(s) directly)
mongodb-0.mongodb.deal-aggregator.svc.cluster.local → 10.244.0.15 (one specific pod)
```

You can see it yourself with a throwaway pod:

```bash
kubectl run dns-test -n deal-aggregator --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "nslookup backend; nslookup mongodb; nslookup mongodb-0.mongodb"
```

> With the `default-deny-all` NetworkPolicy, this test pod can still do DNS lookups thanks to `allow-dns-egress`, but it won't be able to connect to MongoDB. That's the zero-trust setup doing its job.

So the backend connects **straight to the pod IP**. There's no kube-proxy in the middle.

```text
backend pod ──▶ DNS: mongodb → 10.244.0.15 ──▶ 10.244.0.15:27017 (mongodb-0, directly)
```

### Why use a headless Service for MongoDB?

**1. The StatefulSet requires it.**
The StatefulSet points at it with `serviceName: mongodb`. This "governing Service" is what creates the per-pod DNS records like `mongodb-0.mongodb`. Without it, the stable pod names (`mongodb-0`, `mongodb-1`...) wouldn't be addressable by name.

**2. Databases need to reach a *specific* pod, not a random one.**
Load balancing is great for stateless APIs, where any backend pod can serve any request. Databases are different. In a MongoDB replica set:

- `mongodb-0` might be the **primary** (accepts writes).
- `mongodb-1` and `mongodb-2` are **secondaries** (copies).

If a ClusterIP randomly sent a write to a secondary, it would be rejected. Replica set members also need to find **each other** by stable name to replicate. Per-pod DNS gives them exactly that:

```text
mongodb://mongodb-0.mongodb:27017,mongodb-1.mongodb:27017,mongodb-2.mongodb:27017/?replicaSet=rs0
```

The MongoDB driver connects to the members, asks who the primary is, and routes writes itself. The database does its own "load balancing", so a kube-proxy layer would only get in the way.

**3. Stable names survive restarts, even though IPs don't.**
If `mongodb-0` is rescheduled, it gets a **new pod IP**, but it comes back with the **same name** and the **same PVC**. CoreDNS updates the record, and clients reconnect to `mongodb-0.mongodb` without any config change.

### Headless vs. ClusterIP: which one when?

| | ClusterIP (`backend`) | Headless (`mongodb`) |
| :--- | :--- | :--- |
| Virtual IP | Yes, stable | None |
| DNS returns | The ClusterIP | Pod IPs directly |
| Per-pod DNS names | No | Yes, with a StatefulSet |
| Load balancing | kube-proxy, per connection | None: the client picks |
| Best for | Stateless replicas (APIs, web) | Databases, clustered apps, peer discovery |
| Watch out for | Can't target a specific pod | Clients that cache DNS can hold stale IPs |

In DealVault today, MongoDB runs with `replicas: 1`, so `mongodb` and `mongodb-0.mongodb` resolve to the same IP. The headless Service is still the right foundation: it's what the StatefulSet needs, and it's what a future replica set would use.

---

## Part 5: The Response Goes Back

Now the data flows home:

```text
mongodb-0 ──▶ backend pod B ──▶ nginx ──▶ node ──▶ browser
```

The return path uses the **same connections** in reverse. The kernel's connection tracking (`conntrack`) remembers every NAT rewrite it made, so when backend pod B replies to nginx, the source address is rewritten back to `10.96.142.7` automatically. nginx thinks it talked to the ClusterIP the whole time.

### A gotcha: the client IP

nginx forwards the user's IP via `X-Real-IP`, and the backend uses it for per-client rate limiting. But with a NodePort Service and the default `externalTrafficPolicy: Cluster`, kube-proxy may **SNAT** incoming traffic, so nginx sometimes sees a node or tunnel IP instead of the real browser IP.

If the real client IP matters (rate limiting, audit logs), production setups usually put an **Ingress controller** or cloud load balancer in front, use `externalTrafficPolicy: Local`, and make sure the proxy chain passes `X-Forwarded-For` correctly.

---

## Bonus: The Scraper and NetworkPolicies

The scraper is a **CronJob**. Every 12 hours it creates a short-lived pod, which gets its own pod IP, writes to `mongodb:27017`, and exits. Its outbound requests to the deals website leave the cluster through the node, which SNATs them to the node's IP.

All of this is locked down by NetworkPolicies, which work on **pod labels and pod IPs, not Service names**:

```text
Browser ─▶ frontend:8080 ─▶ backend:5000 ─▶ mongodb:27017 ◀─ scraper
                                                               └─▶ internet :80/:443 (public IPs only)
```

- `default-deny-all` blocks everything in the namespace.
- Each component then gets only the flows it needs. MongoDB accepts connections only from `app: backend` and `app: scraper`, and makes no outbound connections at all.

Because kube-proxy rewrites ClusterIP traffic to a pod IP **before** the policy is checked, a rule like "frontend may talk to pods labelled `app: backend` on 5000" works even though nginx dialled the ClusterIP.

> NetworkPolicies are only enforced if your CNI supports them. That's why the local setup uses `minikube start --cni=calico`.

---

## The Full Journey in One Picture

```text
 1. Browser          GET http://<node-or-tunnel>:30080/api/deals
 2. Node             kube-proxy: NodePort 30080 → frontend pod 10.244.0.12:8080
 3. nginx            /api/ → proxy_pass http://backend:5000/
 4. CoreDNS          backend → 10.96.142.7 (ClusterIP)
 5. kube-proxy       10.96.142.7:5000 → backend pod 10.244.0.14:5000 (picked from ready endpoints)
 6. Backend          connect mongodb:27017
 7. CoreDNS          mongodb → 10.244.0.15 (headless: pod IP, no virtual IP)
 8. MongoDB          query runs on mongodb-0, reads from its PVC
 9. Return path      conntrack reverses every NAT → JSON reaches the browser
```

---

## Key Takeaways

- **Three IP ranges, three owners:** node IPs come from your infrastructure, pod IPs from the CNI, and ClusterIPs from the API server.
- **Pod IPs change. Service names don't.** Always connect through a Service name.
- **A ClusterIP is a virtual IP.** kube-proxy turns it into a real pod IP, load balancing across ready pods.
- **The browser lives outside the cluster.** It can only reach what you expose (NodePort, LoadBalancer, Ingress). That's why nginx proxies `/api/` instead of the browser calling `backend` directly.
- **CoreDNS + `search` domains** are why short names like `backend` and `mongodb` just work.
- **Headless Services (`clusterIP: None`) skip the virtual IP.** DNS returns pod IPs directly and each StatefulSet pod gets a stable name, which is what databases and clustered apps need.

---

## Try It Yourself

```bash
# The three kinds of IPs
kubectl get nodes -o wide
kubectl get pods -n deal-aggregator -o wide
kubectl get svc  -n deal-aggregator

# Which pod IPs sit behind each Service right now
kubectl get endpointslices -n deal-aggregator

# A pod's DNS config
kubectl exec -n deal-aggregator deploy/backend -- cat /etc/resolv.conf

# Watch endpoints change during a rollout
kubectl get endpointslices -n deal-aggregator -l kubernetes.io/service-name=backend -w
kubectl rollout restart deployment/backend -n deal-aggregator
```

Watching the endpoints update during a rollout, while the ClusterIP stays exactly the same, is the moment Services really clicked for me.

---

*This post is part of a series on [DealVault](https://github.com/Sulakshana29/deal-aggregator), an open-source DevSecOps portfolio project deployed on Kubernetes. Previous post: [Running a Database as a Kubernetes Deployment? Watch Out for This Rolling-Update Trap](./post1-why-databases-need-statefulsets.md).*
