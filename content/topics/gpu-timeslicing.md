A consumer GeForce cannot be partitioned the way a datacentre card can, and the RTX 4050 in the master laptop is a consumer GeForce. As of checkpoint 45 the platform shares it the simplest honest way: the whole GPU is a schedulable cluster resource, and one session at a time owns all of it.

## What actually shipped

Not the GPU Operator — the plain, boring, documented path:

- `nvidia-container-toolkit` on the host, installed idempotently by `scripts/enable-nvidia-k3s.sh`.
- containerd's default runtime switched to `nvidia` via a drop-in fragment.
- The NVIDIA **device plugin** as a DaemonSet (`manifests/nvidia-device-plugin.yaml`, pinned to GPU-labelled nodes), so the node advertises `nvidia.com/gpu: 1`.
- `SESSION_GPU_LIMIT=1` in the panel: session pods request `nvidia.com/gpu: 1`, carry `NVIDIA_VISIBLE_DEVICES=all`, and land on the GPU host.

Proof from a panel-launched session: `nvidia-smi` inside the pod prints `NVIDIA GeForce RTX 4050 Laptop GPU, 615.78.08, 6141 MiB`.

## The gotcha worth the whole checkpoint

k3s 1.36 ships **containerd 2.x**, which renders config `version = 3` — and renamed the CRI plugin id to `io.containerd.cri.v1.runtime`. The old `io.containerd.grpc.v1.cri` id from containerd 1.x is *silently ignored*. The first enable script wrote the old id plus a `sed` that never matched k3s's single-quoted output, so runc stayed the default runtime and the device plugin started without GPU access:

```text
E factory.go:112] Incompatible strategy detected auto
I main.go:381] No devices found. Waiting indefinitely.
```

The fix is the `config-v3.toml.d/99-nvidia.toml` fragment with the correct plugin id. And after any runtime change, delete the device-plugin pod that already started: it keeps the namespace of the runtime it was created with — the replacement registers immediately.

## What time-slicing would add

Four sessions on one card needs the plugin's `replicas: 4` sharing config — designed, not shipped, and with the honest caveat that time-sliced GPUs do not isolate memory: one student's oversized scene pushes another's frame rate down. Today's one-owner-at-a-time model shares slower but cannot starve anyone.

## Check it yourself

```bash
kubectl get node hari -o jsonpath='{.status.allocatable.nvidia\.com/gpu}{"\n"}'   # 1
kubectl -n kube-system get pods -l name=nvidia-device-plugin-ds                  # 1/1
kubectl -n ldndrc exec deploy/ros2-session-<id> -- nvidia-smi
```
