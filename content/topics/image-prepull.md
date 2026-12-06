The join flow could already register a laptop, get it approved, and install a k3s agent. But the actual point — moving the huge robot-simulation image (~2.4 GB compressed, ~10.8 GB unpacked) onto every new Host — was still done by hand, with a tarball lying around on the master's disk. That works for one laptop standing next to the instructor; it collapses for a room of unknown size. Checkpoint 48 closed the gap: the image now delivers itself, over the LAN, paced so twenty laptops cannot stampede the Wi-Fi.

## The corner shop

`scripts/registry-up.sh` opens a small `registry:2` container on the master and stocks it with the current session image. The instructor runs it once. Two hard-won details inside:

- **The right mover.** The shop speaks plain local-network HTTP. Pushing into it with docker would mean editing the master's `daemon.json` and restarting docker — which hosts the dev cluster. So the script uses the cluster's own toolchain: `k3s ctr images push --plain-http`.
- **The 30-second clerk.** containerd ≥ 2.3 hardcodes a 30 s timeout on blob-commit responses, and a multi-GB blob takes the registry longer to shelve. The script retries until the registry answers "blob exists", then verifies the tag actually landed in the catalog.

## The signpost, then the agent

The join script writes `/etc/rancher/k3s/registries.yaml` **before** the k3s agent's first start — the agent only reads it at boot. The mirror is a `docker.io` rewrite, so pod manifests keep the pretty name `ldndrc/ros2-gz:jazzy-harmonic-<sha>` and containerd silently shops at the master. On a fresh laptop the directory `/etc/rancher/k3s/` does not exist yet and `tee` cannot mkdir — that exact omission cost the first live pull.

## One queue, two at a time

The panel is the ticket dispenser: `IMAGE_PULL_CONCURRENCY` (default 2) laptops pull at once, everyone else sees "position N", and a pulling slot older than 30 minutes auto-frees so an abandoned laptop never jams the line. `crictl pull` prints nothing — the pull runs in the background with a `still pulling…` heartbeat, and the instructor console badge (`image: pulling → ready`) is the real progress light. A laptop whose terminal died mid-join just re-runs the script: the join ticket is kept in the store and re-served for 15 minutes, so no re-approval.

## The failure mode to remember

The mirror is a delivery accelerator, not a dependency: a host that already cached the image still schedules sessions (`IfNotPresent`) when the shop is down. But a host whose signpost was never written pulls from Docker Hub — slowly, or not at all on an offline LAN. The joined-retry path exists for exactly that laptop: re-running the script repairs the signpost, restarts the agent if needed, and retries the missing image.

## Check it yourself

```bash
curl -s http://<master-ip>:5000/v2/_catalog    # the shop is stocked
kubectl get nodes -L ldndrc/host              # joined Hosts
# then watch the Host cards in the admin console: image: pulling → ready
```
