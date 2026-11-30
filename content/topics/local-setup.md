The map explains how LDNDRC works. This lesson is the other half: getting the repository running on your own machine so you can change it and prove the change. It follows `CONTRIBUTING.md` from a clean laptop to a verified local demo.

## The toolchain

You need five things before the first command:

| Tool | Why |
|---|---|
| **Go ≥ 1.26** | builds the control panel |
| **Node ≥ 22** | builds the student UI and this docs site |
| **Docker** | builds images and hosts the k3d nodes |
| **kubectl** | talks to the cluster |
| **k3d** | runs K3s inside Docker for the local demo |

If the repository has tool pins, let them install instead of chasing versions:

```bash
mise install
```

Docker without `sudo` — do this once, then log back in:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
docker ps
```

## Clone the repositories

The docs map is a separate repository. Keep it beside the main project, not inside it:

```bash
git clone https://github.com/GITGUYX8/LDNDRC.git
git clone https://github.com/GITGUYX8/LDNDRC_web.git ~/.ldndrc_doc_web
cd LDNDRC
```

Everything below runs from the main repository unless a step says otherwise.

## Path A — the whole platform on one laptop

This is the fastest loop: a real cluster, control panel, session pod, ingress, and dashboard on one machine in about ten minutes. No GPU or second laptop needed — the demo uses `demo-standin` with `SESSION_GPU_LIMIT=0`.

```bash
# 1. Cluster with ports 80 and 443 published
k3d cluster create ldndrc -p "80:80@loadbalancer" -p "443:443@loadbalancer"
kubectl get nodes

# 2. Build the two images the demo needs, and import them
docker build -t ldndrc/control-panel:dev ./control-panel
docker build -t ldndrc/demo-standin:dev ./images/demo-standin
k3d image import ldndrc/control-panel:dev ldndrc/demo-standin:dev -c ldndrc

# 3. Namespace, secret, and the control plane
kubectl create namespace ldndrc
kubectl -n ldndrc create secret generic ldndrc-control-panel \
  --from-literal=JWT_SECRET="$(openssl rand -hex 32)"
kubectl apply -f manifests/control-panel-rbac.yaml
kubectl apply -f manifests/control-panel-deployment.yaml
kubectl apply -f manifests/control-panel-service.yaml
kubectl apply -f manifests/control-panel-ingress.yaml
kubectl -n ldndrc rollout status deployment/ldndrc-control-panel
```

Do not claim it works until you have seen it work.

```bash
# Expect yes, yes, no — namespace-scoped, and no cluster-wide node listing
kubectl -n ldndrc auth can-i create deployments \
  --as=system:serviceaccount:ldndrc:ldndrc-control-panel
kubectl -n ldndrc auth can-i delete persistentvolumeclaims \
  --as=system:serviceaccount:ldndrc:ldndrc-control-panel
kubectl -n ldndrc auth can-i list nodes \
  --as=system:serviceaccount:ldndrc:ldndrc-control-panel

kubectl -n ldndrc port-forward svc/ldndrc-control-panel 8082:8082 &
curl http://127.0.0.1:8082/healthz   # {"status":"ok"}
```

For the full walkthrough — creating a session, testing the gateway with and without the cookie, and the optional Headlamp dashboard — use the runbook in `docs/local-cluster-headlamp.md`. When you are done, remove everything, including the PVC data:

```bash
k3d cluster delete ldndrc
```

## Iterating on the panel without a cluster

Most Go changes do not need Path A. The panel runs standalone; only pod provisioning is unavailable. Point the three databases at a writable directory because their default is `/var/lib/ldndrc/`:

```bash
mkdir -p /tmp/ldndrc-dev
JWT_SECRET=dev-only \
  CONTROL_PANEL_PORT=8087 \
  ADVERTISE_MDNS=false \
  SESSIONS_DB=/tmp/ldndrc-dev/sessions.json \
  NODES_DB=/tmp/ldndrc-dev/nodes.json \
  DOWNLOADS_DB=/tmp/ldndrc-dev/downloads.json \
  go run ./cmd/server

curl -s http://127.0.0.1:8087/healthz
```

Login, CSRF, sessions (recorded but not provisioned), node registration, the portal, and gateway routes all work here. Anything that needs a real pod belongs in Path A.

## Student UI

`control-panel/web/dist/` is gitignored, and `go build` embeds whatever is there. Build the SPA before you build the binary:

```bash
cd control-panel/web
npm ci
npm run build
```

## Images

Only rebuild the images you changed:

```bash
docker build -t ldndrc/control-panel:dev ./control-panel
docker build -t ldndrc/demo-standin:dev ./images/demo-standin
k3d image import ldndrc/control-panel:dev ldndrc/demo-standin:dev -c ldndrc
```

The real workspace image is roughly 10 GB. Never rebuild it to test a frontend change — use `demo-standin` unless the change is actually inside the session, and see [[workspace-image]] for what the real image carries.

## The docs site

The map you are reading is built from the separate repository:

```bash
cd ~/.ldndrc_doc_web
npm install
npm run build      # validates the graph, then writes dist/
npm run serve      # http://127.0.0.1:8090
```

Lessons live in `content/topics/`, nodes and prerequisites in `content/graph.json`, jargon in `content/glossary.json`. Add a lesson, rebuild, and check the route on the map before opening a PR.

## When it fails

| Symptom | Cause | Fix |
|---|---|---|
| `bind: address already in use` on 80/443 | another web server is running | stop it, or map different host ports in `k3d cluster create` |
| `permission denied` on `/var/lib/ldndrc` | the panel's default DB path needs root | point `SESSIONS_DB`, `NODES_DB`, `DOWNLOADS_DB` at `/tmp/…` |
| session pod stuck in `ImagePullBackOff` | image missing from the k3d nodes | re-run `k3d image import … -c ldndrc` |
| `k3d cluster create` says the cluster exists | an old demo was not torn down | `k3d cluster delete ldndrc`, then retry |
| login page loads but assets 404 | the SPA was never built | `cd control-panel/web && npm run build` |
| `go build` ignores UI changes | embedded `dist/` is stale | rebuild the SPA, then `go build ./...` |

## Where to go next

- Pick your change from the table in [[contributing]] and match it to the verification matrix.
- Understand the local cluster you just built: [[k3d-demo]], then [[control-panel-deploy]].
- Running it day to day: [[ops-cheatsheet]].
- Sharing a GPU safely while you test: [[gpu-timeslicing]].

## Check it yourself

```bash
go version && node --version && docker info >/dev/null && \
  kubectl version --client >/dev/null && k3d version >/dev/null && \
  echo "toolchain ready"
```
