# Issue #3 Notes — Blind Answer Evaluation & Fresh Holdout Co-Design

Reference: https://github.com/aetna000/recall-relay/issues/3

## 1. Reader & Context Budget
- **Reader**: Google Antigravity CLI (`agy`) with `gemini-helium-low`, `relay-v1` prompt, all tools denied, and 16,000-byte UTF-8 evidence cap works cleanly and reproducibly (50/50 pairs completed on both runs with zero errors and `$0.00` OpenRouter spend).
- **Important note on retrieval-to-reader handoff**: Recall Relay packs the top-10 ranked turn IDs verbatim up to 16,000 bytes. For a future round (or secondary track), it may also be worth testing each engine's native context packer (e.g., LEDGE 3.5's chronological session packer + multi-lane budget) under the exact same 16,000-byte ceiling so we can separate *retrieval ranking* from *context assembly*.

## 2. Grading Criteria Suggestions
- **Partial answers on multi-session aggregation** (e.g. summing 4 road trips or counting episodes across sessions): require all essential quantities and the correct aggregate; mark partial sums false.
- **Temporal ordering & duration**: require both correct order and consistent date/duration arithmetic; tolerate harmless ±1-day boundary phrasing only when the underlying dates are explicitly stated and accurate.
- **Knowledge updates**: require the latest superseding fact; penalize answers that hedge by presenting both superseded and updated values as currently true.
- **Abstentions (`_abs`) in the fresh holdout**: agree upfront on a binary abstention rule (true iff the model explicitly declines to answer due to missing evidence, without hallucinating a guess; false if it fabricates a value or abstains on an answerable question).

## 3. Prior Exposure & Confirmatory Sample Size
- **Prior exposure disclosure**: TACTICO's LEDGE 3.5 internal release benchmark evaluated an `N = 200` LongMemEval-S cohort. Before freezing the fresh confirmatory cohort, we should intersect and exclude both the 50 public Recall Relay pilot IDs and any IDs previously inspected by either team (or document overlap explicitly).
- **Sample sizing**: Once both teams grade the blinded 50-question `review.json` packets here, we can measure the empirical paired disagreement rate between AtMem and LEDGE 3.5 and lock the confirmatory `N` together.
