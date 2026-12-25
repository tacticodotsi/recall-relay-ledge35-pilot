# Recall Relay 50 Pilot — AtMem 2.9.3 × LEDGE 3.5 Audit Package

Public audit and collaboration repository for the **TACTICO (LEDGE 3.5) × AtMem** [Recall Relay](https://github.com/aetna000/recall-relay) 50-question pilot (`recall-relay-50-v1`, runner commit `dfee8a6`).

Both teams can inspect every retrieval run, per-question ranking, timing measurement, environment digest, and blinded Gemini Helium review packet here, and continue directly into blind grading and confirmatory holdout design.

## Headline Retrieval Results (N = 50, LongMemEval-S Pilot)

All runs executed on identical Linux `x86_64` / Python `3.12.3` VMs (`jobs=1`, `runner_sha=3c36bcba...`, `dataset=d6f21ea9...`, `manifest=99c2361e...`).

| Run | Profile | N | Hit@1 | Hit@5 | All@5 | MRR@10 | Median ingest / search ms |
|---|---|---:|---:|---:|---:|---:|---:|
| `atmem-50` | AtMem `2.9.3` (no embeddings) | 50 | **0.860** (43/50) | **0.980** | **0.880** | **0.917** | 2913.7 / 133.5 |
| `ledge-bge-r3-50` | LEDGE 3.5 Passive (`bge-small-en-v1.5` uint8 ONNX + BM25 RRF) | 50 | **0.860** (43/50) | 0.920 | 0.800 | 0.887 | 349.0 / 12621.5 |
| `ledge-lexical-r3-50` | LEDGE 3.5 Passive (no-embedding ablation, `encoder=None`) | 50 | **0.840** (42/50) | 0.960 | 0.800 | 0.887 | **1.5 / 283.6** |

### Why Two LEDGE 3.5 Profiles?
LEDGE 3.5 is **one retrieval engine** (`r3_two_hop_retrieve`, `variant="l35_passive"`, commit `e7126ea`) run under two explicitly separated profiles to respect Recall Relay's rule against mixing embedding and no-embedding comparisons:
1. **`ledge-3.5-passive-bge@e7126ea`**: Standard LEDGE 3.5 passive retrieval (BM25 + pinned local `BAAI/bge-small-en-v1.5` uint8 ONNX RRF `k=20`, isolated per case with no disk cache). Best paired against AtMem's local-embedding profile (`atmem_nomic`) as well as `atmem_local`.
2. **`ledge-3.5-passive-lexical@e7126ea`**: Strict no-embedding ablation (`encoder=None`) of the same LEDGE 3.5 two-hop engine, for exact no-embedding parity with `atmem_local`.

## Per-Category Breakdown (Hit@1)

| Category | N | `atmem-50` | `ledge-bge-r3-50` | `ledge-lexical-r3-50` |
|---|---:|---:|---:|---:|
| `knowledge-update` | 9 | 9/9 (1.000) | 9/9 (1.000) | 8/9 (0.889) |
| `multi-session` | 10 | 10/10 (1.000) | 9/10 (0.900) | 10/10 (1.000) |
| `single-session-assistant` | 7 | 7/7 (1.000) | 7/7 (1.000) | 7/7 (1.000) |
| `single-session-preference` | 6 | 3/6 (0.500) | 3/6 (0.500) | 2/6 (0.333) |
| `single-session-user` | 8 | 8/8 (1.000) | 8/8 (1.000) | 8/8 (1.000) |
| `temporal-reasoning` | 10 | 6/10 (0.600) | **7/10 (0.700)** | **7/10 (0.700)** |

## Paired Disagreements (`atmem-50` vs `ledge-bge-r3-50`, Hit@1)
- **Both hit@1 (40)**
- **AtMem only (3)**: `e56a43b9` (multi-session), `gpt4_0a05b494` (temporal), `1d4e3b97` (preference)
- **LEDGE 3.5 BGE only (3)**: `gpt4_65aabe59` (temporal), `gpt4_4929293b` (temporal), `0edc2aef` (preference)
- **Neither (4)**: `gpt4_59149c78`, `0bc8ad92`, `d6233ab6`, `fca70973`

## Blinded Gemini Helium Answer Packets (Ready for Grading)

Both paired answer runs were generated via Recall Relay's default Antigravity CLI reader (`agy`, `gemini-helium-low`, `relay-v1` prompt, 16,000-byte source cap, all tools denied, 50/50 pairs completed with zero errors):
- **`runs/helium-bge-50/review/review.json`** — blinded A/B packet for `atmem-50` vs `ledge-bge-r3-50`
- **`runs/helium-lexical-50/review/review.json`** — blinded A/B packet for `atmem-50` vs `ledge-lexical-r3-50`

### Blind-Grading Hygiene
Per `HELIUM.md` and `PROTOCOL.md`, `review/key.private.json` and the unblinded `first/answers.jsonl` / `second/answers.jsonl` files are **withheld locally** until independent blind grading on `review/review.json` is complete and reconciled. LEDGE 3.5 proprietary engine source code is kept private.

## Repository Contents

- `metadata/environment.json` — full run metadata, SHA-256 digests, VM specs, model pins, and reader profile
- `reports/comparison-50.md` — full `relay.py compare` tables and category breakdown
- `reports/issue-1-response.md` — summary for [`aetna000/recall-relay#1`](https://github.com/aetna000/recall-relay/issues/1)
- `reports/issue-3-notes.md` — co-design notes for [`aetna000/recall-relay#3`](https://github.com/aetna000/recall-relay/issues/3)
- `runs/atmem-50/` — AtMem 2.9.3 50-question retrieval output (`run.json`, `results.jsonl`)
- `runs/ledge-bge-r3-50/` — LEDGE 3.5 Passive (BGE) 50-question retrieval output (`run.json`, `results.jsonl`)
- `runs/ledge-lexical-r3-50/` — LEDGE 3.5 Passive (Lexical) 50-question retrieval output (`run.json`, `results.jsonl`)
- `runs/helium-bge-50/` — `pair.json` and blinded `review/review.json`
- `runs/helium-lexical-50/` — `pair.json` and blinded `review/review.json`
