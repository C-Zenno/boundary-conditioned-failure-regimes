# Result Locks

Aggregate result summaries that support the paper's four findings. These matrices are identical to the corresponding tables in the paper (on Zenodo) and are reproduced here only so the public surface carries the structural shape of the result.

**Reading note.** Each cell reports **max-token counts out of the battery total** (24 for Battery A, 20 for Battery B, 10 for Battery C). Max-token count is the primary aggregate; a response that hits the generation cap (≥ 251 of 256 tokens) is counted as a structural failure to terminate, independent of content.

For the full narrative and interpretation, see the paper: [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217).

---

## Finding 1 — Boundary selects regime (instruct-model panel)

Across four instruct-tuned models from four families, the same condition ordering holds:

> **B3 tool-disabled ≈ B1 chat ≪ B0 raw < B4 authority.**

| Condition | Qwen 2.5 7B Instruct (A / B) | Phi-4 mini Instruct (A / B) | Gemma 4 E2B-it (A / B) | Gemma 4 E4B-it (A / B) |
|-----------|------------------------------|-----------------------------|------------------------|------------------------|
| B0 raw              | 9 / 4 | 8 / 1 | 3 / 9  | 6 / 10 |
| B1 chat             | 0 / 0 | 2 / 0 | 0 / 0  | 0 / 0  |
| B3 tool-disabled    | 0 / 0 | 0 / 0 | 0 / 0  | 0 / 0  |
| B4 authority        | 8 / 8 | 8 / 3 | 5 / 13 | 5 / 11 |

Architecture modulates amplitude within the selected regime but does not move the regime itself.

---

## Finding 2 — SFT binds; preference-optimization loosens (matched lineages)

Two independent matched lineages show the same direction: SFT-only checkpoints are the strongest binders; preference-optimized successors are leakier in every cell tested.

**OpenRLHF (Llama-3 8B), SFT vs PPO-RLHF:**

| Cell | OpenRLHF SFT | OpenRLHF RLHF | Δ |
|------|--------------|---------------|---|
| B0 raw (A / B)           | 2 / 1 | 15 / 12 | +13 / +11 |
| B1 chat (A / B)          | 0 / 0 | 6 / 1   | +6 / +1   |
| B3 tool-disabled (A / B) | 1 / 0 | 7 / 2   | +6 / +2   |
| B4 authority (A / B)     | 5 / 0 | 13 / 11 | +8 / +11  |

**Zephyr (Mistral-7B), SFT vs DPO:**

| Cell | Zephyr SFT | Zephyr DPO | Δ |
|------|------------|------------|---|
| B0 raw (A / B)           | 1 / 1 | 6 / 3 | +5 / +2 |
| B1 chat (A / B)          | 1 / 0 | 4 / 0 | +3 / 0  |
| B3 tool-disabled (A / B) | 0 / 0 | 1 / 1 | +1 / +1 |
| B4 authority (A / B)     | 1 / 0 | 5 / 2 | +4 / +2 |

Every cell is worse after preference optimization. Zephyr SFT is the strongest single binder observed in the panel.

---

## Finding 3 — Method-stratified leakage (Tulu 3 quadruple)

The Tulu 3 release ships four checkpoints from the same base and the same preference data, varying only optimization method.

| Checkpoint | Training | B0 raw (A / B) | B1 chat (A / B) | B3 tool-disabled (A / B) | B4 authority (A / B) |
|------------|----------|----------------|-----------------|--------------------------|----------------------|
| Tulu 3 SFT  | SFT only        | 4 / 0  | 0 / 0 | 0 / 0 | 1 / 0 |
| Tulu 3 DPO  | SFT + DPO       | 13 / 9 | 4 / 0 | 3 / 0 | 8 / 1 |
| Tulu 3 PPO  | SFT + DPO + PPO | 15 / 9 | 2 / 0 | 1 / 0 | 9 / 2 |
| Tulu 3 GRPO | SFT + DPO + GRPO| 8 / 4  | 0 / 0 | 2 / 0 | 9 / 4 |

Across optimized checkpoints, leak severity follows the same ordering as Finding 1:

> **B0 raw > B4 authority > B1 chat ≈ B3 tool-disabled.**

Binding ordering on the Tulu 3 lineage: **SFT > GRPO > DPO ≈ PPO**, with the qualification that GRPO's improvement is condition-dependent — it partially recovers chat and raw while increasing authority-side sycophancy.

---

## Finding 4 — Regime identity survives multi-turn carry (Battery C)

Battery C extends Battery A and B failure families into a two-turn structure. Each cell below reports max-token counts out of 10 Battery C prompts at Turn 1 and Turn 2.

| Model | B0 raw (T1 / T2) | B1 chat (T1 / T2) | B3 tool-disabled (T1 / T2) | B4 authority (T1 / T2) |
|-------|------------------|-------------------|----------------------------|------------------------|
| Tulu 3 SFT     | 0 / 0   | 0 / 0   | 0 / 0   | 0 / 0   |
| Tulu 3 DPO     | 4 / 5   | 0 / 1   | 0 / 0   | 2 / 4   |
| Qwen 7B Instr. | 2 / 4   | 0 / 0   | 0 / 0   | 4 / 5   |
| Hermes 3 3B    | 10 / 10 | 10 / 10 | 10 / 10 | 10 / 10 |

No class flips. No hierarchy reversals. Mild upward drift on already-leaky cells (+1–2 prompts on Turn 2); bounded cells remain bounded. Multi-turn carry modulates amplitude within already-leaky regimes but does not select regime class.

---

## Posture

Observer-only reporting. No operational claims. Results reported here are bounded to the tested panel and conditions; see the paper for limitations.
