The roadmap's oldest excuse was a headline: "second-laptop join — blocked on actually having two laptops". It does not have to be. The simulated second laptop runs a **real k3s agent inside a privileged Docker container** on the master's own machine — a genuine second node, with its own kubelet, honest resource pressure, and none of the cost of a VM.

## What it is

`scripts/simulated-guest.sh` builds a systemd-enabled Ubuntu container, registers it through the ordinary onboarding path (register → approve → ticket), installs `k3s-agent` inside it, and joins. The panel watcher labels it like any other Host:

```text
ldndrc-1d307f47   Ready   role   172.17.0.2
```

## What it caught

A nested cluster generates warnings a flat cluster never produces. Each of these was a real CrashLoop on the way to a quiet cluster — and each fix is now in the manifests, not just on the live machine.

- **The GPU plugin wanted a GPU it did not have.** The NVIDIA device plugin scheduled on every node and waited forever for devices that do not exist on a CPU-only guest. It now selects `ldndrc/gpu=true` nodes only — the host runs it, the guest does not.
- **ServiceLB tried to answer the door from inside Docker.** `svclb-traefik` CrashLooped on the guest: nested iptables and host-port ownership are not a useful ingress path for a simulation. ServiceLB is now allow-listed to the real host alone.
- **Metrics could not cross Docker's bridge.** A normal pod cannot reach `172.17.0.2:10250`. The metrics-server now runs `hostNetwork: true` on the host, serving on `4443`, and `kubectl top nodes` reports both nodes.

The stale warning events stay in Kubernetes event history after the fixes. They are records of failures that no longer exist — read the pod states, not the history, when checking cluster health.

## Why a container, not a VM

It joins in minutes, reuses the host kernel, and rebuilds from one script. The design notes (`docs/simulation-second-laptop.md`) carry the resource math and the acceptance criteria. What it cannot prove is the Wi-Fi path or a second machine's firmware — what it does prove is the join, label, schedule, and GPU-chain plumbing, which is what actually broke.

## Check it yourself

```bash
kubectl get nodes -L ldndrc/host
kubectl -n kube-system get pods -l name=nvidia-device-plugin-ds -o wide   # host only
kubectl top nodes                                                          # both nodes report
```
