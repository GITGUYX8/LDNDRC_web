The join flow could already register a laptop, get it approved, and install a k3s agent. But the actual point — moving the huge robot-simulation image (~2.4 GB compressed, ~10.8 GB unpacked) onto every new Host — was still done by hand, with a tarball lying around on the master's disk. That works for one laptop standing next to the instructor; it collapses for a room of unknown size. Checkpoint 48 closed the gap: the image now delivers itself, over the LAN, paced so twenty laptops cannot stampede the Wi-Fi.

## Why this shape (and not the alternatives)

Four mechanisms were considered before building. Recording the decision because the question comes back every time the LAN feels slow:

| Option | Verdict | Why |
|---|---|---|
| **LAN registry on the master** | chosen | Content-addressed and deduplicated — pull once per host, ever. Resumable per layer. Works fully offline. The only option that speaks the cluster runtime's native language. |
| **Docker Hub pull** | fallback only | Needs classroom internet, pulls N× 2.4 GB through the venue uplink, exposes the image publicly. Legitimate use: push it the night before from a fast connection as a backup source. |
| **NFS shared storage** | ruled out | NFS shares a filesystem; the runtime needs OCI content in its own store. Best case it degrades into "copy a tarball, still import manually" — with an extra server as a failure mode. Fine later for shared datasets, never for images. |
| **Torrent / P2P** | parked | Right instinct (avoid a master bottleneck), wrong scale: under ~30 hosts the master serving ~36 GB once is a non-problem. The polished version of this idea (CNCF Dragonfly) is the revisit trigger. |

Inside the chosen shape, the mirror is a `docker.io` rewrite: pod manifests keep the pretty name `ldndrc/ros2-gz:jazzy-harmonic-<sha>` and containerd silently shops at the master. The mirror is a delivery accelerator, not a dependency — a host that already cached the image still schedules sessions (`IfNotPresent`) when the shop is down.

## The corner shop

`scripts/registry-up.sh` opens a small `registry:2` container on the master and stocks it with the current session image. The instructor runs it once. Three hard-won details inside:

- **The right mover.** The shop speaks plain local-network HTTP. Pushing into it with docker would mean editing the master's `daemon.json` and restarting docker — which hosts the dev cluster. So the script uses the cluster's own toolchain: `k3s ctr images push --plain-http`.
- **The name hunt.** Containerd registers docker-save imports under a normalized name (`docker.io/ldndrc/…`), so the script never guesses: it resolves the stored name by matching literal / normalized / fragment forms before tagging.
- **The 30-second clerk.** containerd ≥ 2.3 hardcodes a 30 s timeout on blob-commit responses, and a multi-GB blob takes the registry longer to shelve. Crucially, the registry finishes that commit in the background even after the client gives up — so the script retries until it sees "blob exists", then verifies the tag actually landed in the catalog.

The script also refuses early if the advertised IP (default `192.168.4.1`, the onboarding-AP address) is not bound to the machine — otherwise a push dials out the default gateway into nothing.

## The signpost, then the agent

The join script writes `/etc/rancher/k3s/registries.yaml` **before** the k3s agent's first start — the agent only reads it at boot. On a fresh laptop the directory `/etc/rancher/k3s/` does not exist yet and `tee` cannot mkdir — that exact omission cost the first live pull, so the script creates the directory first. If the agent is already running (a re-run), the script restarts it so the signpost is read.

## One queue, two at a time

The panel is the ticket dispenser: `IMAGE_PULL_CONCURRENCY` (default 2) laptops pull at once, everyone else sees "position N", and a pulling slot older than 30 minutes auto-frees so an abandoned laptop never jams the line. `crictl pull` prints nothing — the pull runs in the background with a `still pulling…` heartbeat, and the instructor console badge (`image: pulling → ready`) is the real progress light. A laptop whose terminal died mid-join just re-runs the script: the join ticket is kept in the store and re-served for 15 minutes, so no re-approval. A laptop that joined but whose pull failed takes the joined-retry path: re-running the script repairs the signpost, restarts the agent if needed, and retries the missing image.

## Six ways it broke the first night

The flow was proven on a real second laptop, and the laptop won six times before it worked. Each is a lesson worth keeping:

1. **The silent mint loop** — the panel couldn't reach the cluster's API server from the host network (dead service VIP), and every poll's token mint failed with a 500 the script was quiet about. Fix: point the panel at the node-local API server, and make the script log every non-200 poll.
2. **The stale address** — a hardcoded master join URL outlived four DHCP drifts. Fix: the panel derives its LAN address from the routing table at startup; explicit env still wins.
3. **The one-show ticket** — the join token was shown exactly once; any re-run after that got "approved" with no credentials. Fix: store the token server-side and re-serve it on re-polls, re-minting only past its TTL.
4. **The booby-trapped default** — the script header promised a 600 s enrollment timeout that the code never had; under `set -u` every run without the env var crashed. Fix: a real default.
5. **The invisible trailing space** — laptops without `jq` fell back to a crude JSON parser that maps the closing brace to a space, and Go sorts map keys alphabetically, so `status` landed last: the parser produced `approved `, which never matched `approved)`. Every laptop looped silently on "approved". Fix: trim trailing whitespace — and a regression test for it.
6. **The missing folder** — `/etc/rancher/k3s/` doesn't exist on a fresh laptop until the installer runs, and `tee` cannot mkdir, so the signpost write failed and the agent joined with no mirror. Fix: `mkdir -p` first.

The meta-lesson: none of these were caught by unit tests alone. They were caught by watching a real laptop fail, and each fix is now guarded by a test or a log line.

## The instructor's runbook

```bash
# once, on the master — open and stock the shop:
./scripts/registry-up.sh
# the panel announces the registry automatically; restart the panel
# after any network change on the master:
kubectl -n ldndrc delete pod -l app.kubernetes.io/name=ldndrc-control-panel
```

Students see: one script download, one run, one yes/no, one silent wait.

## Check it yourself

```bash
curl -s http://<master-ip>:5000/v2/_catalog    # the shop is stocked
kubectl get nodes -L ldndrc/host              # joined Hosts
kubectl -n ldndrc logs deploy/ldndrc-control-panel | grep auto-derived
# then watch the Host cards in the admin console: image: pulling → ready
```
