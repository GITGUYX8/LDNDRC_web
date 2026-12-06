The workspace image is roughly 10 GB. That is not a build problem — it is a planning problem, because every Host has to hold it.

## The numbers that matter

| Item | Budget |
|---|---|
| Image, compressed (in the LAN registry) | ~2.4 GB |
| Image, unpacked on every Host | ~10.8 GB |
| Free disk the join gate requires | ≥25 GB |
| Student home PVC | `5Gi` |

Multiply the unpacked number by the number of Hosts. A five-laptop workshop is asking for ~54 GB of image storage before a single student has saved a file — which is why the join gate refuses laptops under 25 GB free.

## What the compression work bought

The compression checkpoint recorded what each layer costs and which ones can be squashed or reordered. The result was a smaller image and a documented number, so "it fits on a workshop laptop" became a measurement rather than a hope.

## The failure mode

`ImagePullBackOff` on a session pod usually means the image is missing on the node that got scheduled — not that the local registry is down. On a joined Host, check two things before anything else: the mirror signpost (`/etc/rancher/k3s/registries.yaml`) and the console badge — a host that joined but never finished its pre-pull has a badge stuck on `pulling`. Re-running the join script retries it: see [[image-prepull]].

## Check it yourself

```bash
docker images | grep ldndrc
df -h /var/lib/rancher
```
