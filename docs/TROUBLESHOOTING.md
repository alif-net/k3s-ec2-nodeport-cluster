# Troubleshooting

| Symptom | Check |
|---|---|
| `ssh` times out | Instance running? Security group SSH rule still matches your current IP? |
| Worker: `curl -k https://SERVER_PRIVATE_IP:6443/cacerts` times out | TCP 6443 from `k3s-cluster-sg`; worker in the same security group; private IP, not public |
| Agent stuck at `Starting k3s-agent` | `sudo journalctl -u k3s-agent -n 40 --no-pager -l` on the worker |
| `token CA hash does not match` / `401 Unauthorized` | Token incomplete. Run `sudo /usr/local/bin/k3s-agent-uninstall.sh`, then join again with the full token |
| `kubectl` on a worker: `localhost:8080 refused` | Expected. Run `kubectl` on the server |
| Node `NotReady` | Wait a minute; check UDP 8472 and TCP 10250 rules; `sudo systemctl status k3s-agent` |
| Pod `ImagePullBackOff` | `sudo k3s kubectl -n k3s-lab describe pods`; image name and tag; node internet access |
| Pod `Pending` | `describe pod` events: insufficient CPU or memory? |
| Server IP returns 200 but worker IPs time out | Overlay blocked: UDP 8472 (not TCP) and TCP 30080 from the group |
| Browser fails but `curl` works | TCP 30080 from your current IP; `http://`, not `https://`; public IP |
| `localhost:30080` fails | Test NodePorts with private node IPs instead |

## Useful commands (server)

```bash
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A -o wide
sudo k3s kubectl -n k3s-lab get events --sort-by=.lastTimestamp
sudo k3s kubectl -n k3s-lab logs deployment/task-manager --tail=80
sudo k3s kubectl -n k3s-lab describe svc task-manager
sudo k3s kubectl -n k3s-lab get endpointslices -l kubernetes.io/service-name=task-manager
sudo k3s crictl images
```
