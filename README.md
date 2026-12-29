# Kubernetes on AWS EC2 with K3s: 3-node cluster + NodePort

A three-node Kubernetes cluster built by hand on AWS EC2 with [K3s](https://k3s.io):
one control-plane server and two worker agents on Ubuntu 24.04. A containerized
web app runs as a Deployment and is exposed through a NodePort Service, so it
answers on port `30080` of **every** node, even the ones that don't run the Pod.

## Architecture

```mermaid
flowchart LR
  you["Laptop<br/>ssh + kubectl"] -->|ssh 22| S
  browser["Browser"] -->|"any node :30080"| W2
  hub[("Docker Hub<br/>image")] -.->|pull| W1

  subgraph AWS["AWS default VPC · security group k3s-cluster-sg"]
    S["k3s-server<br/>control plane<br/>API :6443 · scheduler · controllers · SQLite"]
    W1["k3s-worker-1<br/>agent: kubelet · containerd · kube-proxy<br/>Pod task-manager"]
    W2["k3s-worker-2<br/>agent: kubelet · containerd · kube-proxy"]
    W1 -->|"join + report :6443"| S
    W2 -->|"join + report :6443"| S
    W2 <-->|"Flannel VXLAN UDP 8472"| W1
  end
```

A request to `worker-2:30080` is matched by kube-proxy's rules on worker-2 and
forwarded through the Flannel overlay to the ready Pod on worker-1
(`externalTrafficPolicy: Cluster`). More detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## What this project covers

- Designing one security group with **self-referencing rules** so nodes can reach
  each other, while SSH and the app port are open only to my own IP
- Installing a K3s server and joining two agents with the server's **private** IP
  and the node token (read with `read -s`, never echoed or saved in history)
- A Deployment with readiness and liveness probes, resource requests and limits
- A **NodePort** Service on `30080` reachable through all three nodes
- **Self-healing**: deleting the Pod makes the ReplicaSet create a new one
- **Scaling** a stateless Deployment to 5 replicas across the nodes
- Cleaning up the namespace, then terminating the instances

## Nodes

| Name | Role | Type | Disk |
|---|---|---|---|
| `k3s-server` | K3s server (control plane) | t3.medium | 20 GiB gp3 |
| `k3s-worker-1` | K3s agent | t3.small | 20 GiB gp3 |
| `k3s-worker-2` | K3s agent | t3.small | 20 GiB gp3 |

All three use Ubuntu Server 24.04 LTS in the same default VPC (`eu-central-1`).

## Security group `k3s-cluster-sg` (inbound)

| Protocol | Port | Source | Why |
|---|---|---|---|
| TCP | 22 | my IP /32 | SSH |
| TCP | 6443 | `k3s-cluster-sg` | Kubernetes API: agents join and report here |
| UDP | 8472 | `k3s-cluster-sg` | Flannel VXLAN: Pod traffic between nodes |
| TCP | 10250 | `k3s-cluster-sg` | kubelet (logs, exec, metrics) |
| TCP | 30080 | `k3s-cluster-sg` | NodePort tests from inside the VPC |
| TCP | 30080 | my IP /32 | NodePort from my browser |

A security group can't reference itself while it's being created, so the group
is created with the SSH rule first and the self-referencing rules are added after.

## Repository layout

```text
manifests/
  task-manager.yaml          Namespace k3s-lab, Deployment, NodePort Service :30080
  stateless-nginx-demo.yaml  Stateless Nginx Deployment for the scaling exercise
scripts/
  01-install-server.sh       Install the K3s server (run on the server)
  02-join-worker.sh          Join a worker: asks for the server private IP and token
  03-verify-cluster.sh       Nodes and system pods
  04-deploy.sh               Apply the app and wait for the rollout
  05-test-nodeports.sh       curl :30080 on all three private IPs
  06-cleanup-app.sh          Delete namespace k3s-lab (asks for confirmation)
  07-remove-cluster.sh       Uninstall K3s from a node
docs/
  ARCHITECTURE.md
  TROUBLESHOOTING.md
```

## Run it

### 1. Server (on `k3s-server`)
```bash
bash scripts/01-install-server.sh
sudo cat /var/lib/rancher/k3s/server/node-token   # copy privately
```

### 2. Workers (on each worker)
```bash
bash scripts/02-join-worker.sh   # enter the server PRIVATE IP, paste the token (hidden)
```

### 3. Verify and deploy (on the server)
```bash
bash scripts/03-verify-cluster.sh        # expect 3 nodes Ready
bash scripts/04-deploy.sh                # Pod 1/1 Running, Service 80:30080/TCP
```

### 4. Test every node
```bash
export SERVER_PRIVATE_IP="<server-private-ip>"
export WORKER1_PRIVATE_IP="<worker1-private-ip>"
export WORKER2_PRIVATE_IP="<worker2-private-ip>"
bash scripts/05-test-nodeports.sh        # HTTP/1.1 200 OK from all three
```
From a browser: `http://<any-node-public-ip>:30080`

### 5. Self-healing and scaling
```bash
sudo k3s kubectl -n k3s-lab get pods -o wide -w          # terminal 1
sudo k3s kubectl -n k3s-lab delete pod <pod-name>        # terminal 2

sudo k3s kubectl apply -f manifests/stateless-nginx-demo.yaml
sudo k3s kubectl -n k3s-lab scale deployment/nginx-demo --replicas=5
sudo k3s kubectl -n k3s-lab get pods -o wide
sudo k3s kubectl -n k3s-lab delete deployment nginx-demo
```

### 6. Clean up
```bash
bash scripts/06-cleanup-app.sh           # type DELETE-LAB
```
Then terminate the three EC2 instances and delete the security group.

## Container image

`manifests/task-manager.yaml` uses `docker.io/bongodev/task-manager:latest`, the lab's Nginx-based
task manager image (port 80). In production I would pin it by digest.

## Key points

- Agents must use the server's **private** IP in `K3S_URL`; public IPs are for SSH
  and the browser.
- `kubectl` on a worker falls back to `localhost:8080`. The admin kubeconfig lives
  only on the server.
- The scheduler picks the node; the ReplicaSet keeps the replica count. Neither
  guarantees an even spread across nodes.
- NodePort is a cluster rule, unlike `kubectl port-forward`, which stops when the
  terminal closes.

## Production differences

A single server is a single point of failure for the control plane. In
production I would use a managed control plane (Amazon EKS) or three K3s servers
with embedded etcd, expose the app through a LoadBalancer or Ingress with HTTPS
instead of NodePort, pin images by digest, keep secrets in a secrets manager and
run `kubectl` from my laptop or a GitOps tool instead of SSH.

## Author

Shajjad Alif · [GitHub](https://github.com/alif-net)
