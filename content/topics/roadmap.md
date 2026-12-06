The roadmap is written in plain language on purpose. It is the document that keeps the project honest about the difference between "it works on my machine" and "a room of students can use it".

## The status map

| Colour | Meaning |
|---|---|
| Green | Built and tested on real machines |
| Amber | Half-ready — works partly, needs the next step |
| Red | Missing — real remaining work |

## Where the tracks stand (Dec 2026)

| Track | State | Note |
|---|---|---|
| **R1** Old paths | done | nothing |
| **R2** Memory | done | full-disk sessions survived a pod delete *and* a reboot (CP42) |
| **R3** Click safety | done | login exempted from CSRF, fixed and verified live (CP40) |
| **R4** Student site | mostly done | the pretty 3D viewer is the remaining slice — the sim streams data, the browser view is not the final one |
| **R5** Welcoming laptops | mostly done | portal live (CP41/43), simulated second laptop live (CP46), image pre-pull proven on a real second laptop (CP48) |
| **R6** Real robot world | done | 10.8 GB image, live sim, GPU sessions on the RTX 4050 (CP45) |
| **R7 + P5/P6** | left | encryption, limits, dashboards, Windows path, tidy docs |

The map itself was refreshed in checkpoint 44 against the repo and the live cluster, row by row — the login fix and R2-final were still marked "next" in a document written three weeks before they shipped. That decay is exactly why this page exists.

## The next things, in order

1. **The pretty viewer.** The sim streams data; the browser view is not the final one.
2. **Second-laptop polish.** Deny-and-expire for approved-but-never-joined nodes, formal transfer timings (Wi-Fi vs wired), image slimming — the ~1–1.5 GB candidates are already measured.
3. **Ops debt.** `systemctl enable k3s` at boot, a DHCP reservation for the master's drifting address, orphaned session deployments, the dead in-cluster service VIP.
4. **R7 hardening.** Encryption at rest, resource limits, operator dashboards, the Windows path.

## Why this page exists

Because "done" is a claim, and claims decay. Every row here is tied to a checkpoint or a live verification elsewhere in this map. If a row has no proof, it is not done — that is the rule from [[dev-timeline]], applied forward.

## Check it yourself

```bash
git log --oneline -15
ls local_dev_docs/checkpoint-4*.md | wc -l
```

Read the last few checkpoints and compare them to the table. Where they disagree, the checkpoints win.
