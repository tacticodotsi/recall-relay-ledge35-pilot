# Issue #1 Response — LEDGE 3.5 Passive Integration

Reference: https://github.com/aetna000/recall-relay/issues/1

- [x] **Native source turn IDs confirmed**: LEDGE 3.5's passive retrieval path (`r3_two_hop_retrieve`, `variant="l35_passive"`) preserves exact original turn IDs (`RetrievalPassage.source_id`) end-to-end and returns up to 10 unique source turn IDs best-first. No string matching or separate evidence track is needed.
- [x] **Connected via `LEDGE_RELAY_CMD`** using a private wrapper script (isolated per-case ingestion with zero question access during ingest, no cross-case disk cache, stdout JSON only).
- [x] **Exact versions & profiles documented**:
  - Harness commit: `dfee8a6` (`runner_sha=3c36bcba...`)
  - AtMem: `2.9.3` (`adapters/atmem_local.py`, reproduced `43/50` Hit@1 = `0.860`, MRR@10 = `0.917`)
  - LEDGE 3.5 standard passive: `ledge-3.5-passive-bge@e7126ea` (BM25 + pinned `BAAI/bge-small-en-v1.5` uint8 ONNX, `Hit@1=0.860`, `Hit@5=0.920`, `MRR@10=0.887`)
  - LEDGE 3.5 no-embedding ablation: `ledge-3.5-passive-lexical@e7126ea` (`encoder=None`, `Hit@1=0.840`, `Hit@5=0.960`, `MRR@10=0.887`)
- [x] **Paired AGY Gemini Helium Low blind review packets generated**:
  - `runs/helium-bge-50/review/review.json` (50/50 pairs, `atmem-50` vs `ledge-bge-r3-50`)
  - `runs/helium-lexical-50/review/review.json` (50/50 pairs, `atmem-50` vs `ledge-lexical-r3-50`)
  - `key.private.json` and raw unblinded `answers.jsonl` are withheld locally until blind grading is complete.
