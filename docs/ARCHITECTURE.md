# Architecture

## Components

| Where | Component | Job |
|---|---|---|
| `k3s-server` | API server (`:6443`) | Single entry point; every other component talks only to it |
| `k3s-server` | Scheduler | Chooses a node for each new Pod, based on resource requests |
| `k3s-server` | Controller manager | Reconciles desired vs actual state (ReplicaSet recreates Pods) |
| `k3s-server` | Datastore (SQLite) | Cluster state; K3s uses SQLite for a single server, etcd for HA |
| every node | kubelet (`:10250`) | Runs the Pods assigned to its node, reports health |
| every node | containerd | Pulls images and runs containers |
| every node | kube-proxy | iptables rules for Services, including NodePort `30080` |
| every node | Flannel (CNI) | Pod IPs (`10.42.x.x`) and VXLAN overlay between nodes (UDP `8472`) |

The K3s server also runs a kubelet, so it shows up in `kubectl get nodes` and can
run Pods too.

## Request path

```mermaid
sequenceDiagram
  participant B as Browser
  participant W2 as worker-2 (no Pod)
  participant F as Flannel overlay
  participant W1 as worker-1 (Pod)
  B->>W2: GET http://worker2-public-ip:30080
  W2->>W2: kube-proxy rule: 30080 → task-manager endpoints
  W2->>F: forward to Pod IP 10.42.x.x
  F->>W1: VXLAN, UDP 8472
  W1->>W1: Nginx in the Pod answers on :80
  W1-->>B: response back the same way
```

`externalTrafficPolicy: Cluster` lets any node forward to a ready endpoint on
another node. With `Local`, only nodes that run a ready Pod would answer.

## What happens on `kubectl apply`

1. `kubectl` sends the manifest to the API server.
2. The API server validates it and stores the desired state.
3. The Deployment controller creates a ReplicaSet, which creates a Pod.
4. The scheduler binds the Pod to a node with enough free resources.
5. That node's kubelet asks containerd to pull the image and start the container.
6. Flannel gives the Pod an IP; once the readiness probe passes, the Pod is added
   to the Service endpoints.

## Addresses

EC2 public IPs are NAT addresses; the instance itself only sees its private IP.
Agents join with the server's private IP, internal tests use private IPs, and the
browser uses public IPs. Stopping and starting an instance changes its public IP
but keeps its private IP.
