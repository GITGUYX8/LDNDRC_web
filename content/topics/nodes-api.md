A laptop that wants to become a Host has no credential. The nodes API is built around that fact: it lets strangers knock, but only an operator can open the door.

## The states

```text
register → pending → approved → joined
                  └─▶ denied
                approved ─▶ expired   (never joined within the token TTL)
```

## Register — unauthenticated by design

```bash
curl -X POST $BASE/api/nodes/register \
  -H 'Content-Type: application/json' \
  -d '{"hostname":"laptop-a","os":"linux","arch":"amd64",
       "cpu":12,"ram_gb":32,"gpu":"NVIDIA RTX"}'
# → {"id":"<id>","status":"pending"}
```

This endpoint is rate-limited and can require an optional pre-shared `JOIN_KEY`. It cannot be CSRF-protected, because the caller has no session yet. Re-registering the same hardware fingerprint returns the same record unchanged — re-runs are safe, and *that* is also why the fingerprint must include the machine profile: the same laptop with different declared specs is a different record.

## Approve — operator only

```bash
curl -X POST $BASE/api/nodes/<id>/approve -H "Authorization: Bearer $TOKEN"
curl -X POST $BASE/api/nodes/<id>/deny -H "Authorization: Bearer $TOKEN" -d '{"reason":"unknown device"}'
```

Approval is a human decision, and it is the security boundary. Hardware checks tell you whether a machine *can* be a Host; this tells you whether it *may* be one.

## Poll — the token, kept and re-served

```bash
curl $BASE/api/nodes/<id>
# {"status":"approved","k3s_url":"https://192.168.1.50:6443",
#  "k3s_token":"K10...","node_name":"ldndrc-<id>",
#  "image":"ldndrc/ros2-gz:<sha>","registry":"http://<master-ip>:5000",
#  "can_pull":true,"queue_position":0}
```

The token is minted on the **first poll after approval** — but it is then **kept server-side and re-served on every approved poll** (never exposed in admin listings). A laptop whose terminal died mid-join re-runs the script and receives the same ticket without re-approval. A stale token is re-minted only after its TTL passes, and an approved laptop that never joins ages out to `expired`.

If `K3S_JOIN_URL` is unset *and* the panel cannot detect its LAN address, approved polls answer `503`. That is a configuration error, not a bug.

## The pull queue — turn-taking for a 2.4 GB download

Approved and joined polls also carry the image pre-pull turn info:

- `image` + `registry` — what to pull and from where (the LAN registry, announced automatically by the panel),
- `can_pull` — a free slot exists (`IMAGE_PULL_CONCURRENCY`, default 2), or this host is already pulling,
- `queue_position` — how many fresh pullers are ahead.

Progress is reported back:

```bash
curl -X POST $BASE/api/nodes/<id>/pull-status \
  -H 'Content-Type: application/json' -d '{"event":"started"}'
# events: started → done | failed   (same id-knowledge auth as diagnostics)
```

A "pulling" slot older than 30 minutes auto-frees, so an abandoned laptop never jams the queue. See [[image-prepull]] for why the queue exists.

## Joined — confirmed, not assumed

A 5-second in-cluster watcher looks for Ready nodes and labels them `role=host`. Only then is the node marked `joined`. This is why approval and readiness are separate states: approving a laptop that never manages to join should be visible, not hidden.

## The demo shortcut

`AUTO_APPROVE=true` exists for development. It is never used in a workshop, because it removes the only human check in the onboarding path.

## Check it yourself

```bash
curl -s $BASE/api/nodes -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
kubectl get nodes -L node-role.kubernetes.io/role
```
