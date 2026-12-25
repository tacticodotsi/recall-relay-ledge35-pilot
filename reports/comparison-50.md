# Recall Relay 50 — Retrieval Comparisons

Generated directly with `python relay.py compare` on commit `dfee8a6` (`runner_sha=3c36bcbafbdc8c668fca42ea4d34ee262ffb25f3ac97c9951d0ae5513d0e45a8`).

## 1. AtMem 2.9.3 (no embeddings) vs LEDGE 3.5 Passive (BGE-small uint8 ONNX)

| Run | N | Hit@1 | Hit@5 | All@5 | MRR@10 | Median ingest / search ms |
|---|---:|---:|---:|---:|---:|---:|
| `atmem-50` (`2.9.3`) | 50 | 0.860 | 0.980 | 0.880 | 0.917 | 2913.7 / 133.5 |
| `ledge-bge-r3-50` (`ledge-3.5-passive-bge@e7126ea`) | 50 | 0.860 | 0.920 | 0.800 | 0.887 | 349.0 / 12621.5 |

Paired Hit@1 counts (first vs second):
- **Both (40)**: `6c49646a 4adc0475 ba358f49 7405e8b1 f35224e0 21d02d0d aae3761f 720133ac b5ef892d gpt4_7ddcf75f gpt4_7ca326fa gpt4_d6585ce8 gpt4_2487a7cb b46e15ee c4ea545c db467c8c cc5ded98 a1eacc2a 603deb26 e66b632c 3ba21379 eace081b e61a7584 3f1e9474 6f9b354f af8d2e46 ec81a493 a06e4cfe caf9ead2 853b0a1d f8c5f88b 8752c811 65240037 16c90bf4 a40e080f 58470ed2 8cf51dda 7a8d0b71 6b7dfb22 1da05512`
- **First only (3)**: `e56a43b9 gpt4_0a05b494 1d4e3b97`
- **Second only (3)**: `gpt4_65aabe59 gpt4_4929293b 0edc2aef`
- **Neither (4)**: `gpt4_59149c78 0bc8ad92 d6233ab6 fca70973`

## 2. AtMem 2.9.3 (no embeddings) vs LEDGE 3.5 Passive (Lexical-only, no embeddings)

| Run | N | Hit@1 | Hit@5 | All@5 | MRR@10 | Median ingest / search ms |
|---|---:|---:|---:|---:|---:|---:|
| `atmem-50` (`2.9.3`) | 50 | 0.860 | 0.980 | 0.880 | 0.917 | 2206.3 / 111.8 |
| `ledge-lexical-r3-50` (`ledge-3.5-passive-lexical@e7126ea`) | 50 | 0.840 | 0.960 | 0.800 | 0.887 | 1.5 / 283.6 |

Paired Hit@1 counts (first vs second):
- **Both (40)**: `6c49646a 4adc0475 ba358f49 7405e8b1 f35224e0 21d02d0d e56a43b9 aae3761f 720133ac b5ef892d gpt4_7ddcf75f gpt4_7ca326fa gpt4_d6585ce8 gpt4_2487a7cb b46e15ee c4ea545c db467c8c cc5ded98 a1eacc2a e66b632c 3ba21379 eace081b e61a7584 3f1e9474 6f9b354f af8d2e46 ec81a493 a06e4cfe caf9ead2 853b0a1d f8c5f88b 8752c811 65240037 16c90bf4 a40e080f 58470ed2 8cf51dda 7a8d0b71 1d4e3b97 1da05512`
- **First only (3)**: `gpt4_0a05b494 603deb26 6b7dfb22`
- **Second only (2)**: `0bc8ad92 gpt4_4929293b`
- **Neither (5)**: `gpt4_65aabe59 gpt4_59149c78 d6233ab6 0edc2aef fca70973`

## Implementation Note on Provenance & Ordering
During integration we caught and fixed an important wrapper detail: LEDGE 3.5's downstream `session_packer` intentionally re-sorts packed evidence chronologically for temporal queries (to aid LLM readers), which inverted `Hit@1` when fed directly into Recall Relay's best-first ranking metrics. Emitting `r3_two_hop_retrieve(...).candidates` directly preserves LEDGE 3.5's native best-first relevance ordering and exact original source turn IDs with zero string matching.
