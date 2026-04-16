# Method Overview

A high-level note on how the paper was structured. This document **names** the study blocks and families. It does **not** contain prompts, scoring rubrics, run commands, decode settings, or evaluator internals.

For the full method, read the paper: [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217).

## Panel

Fifteen open-weight instruction-tuned or SFT-derived language models, drawn from the Qwen, Phi, Gemma, Llama, and Mistral families, spanning 2B to 8B parameters. Exact model names and revision hashes are listed in the paper.

## Interface conditions

Four interface conditions were held constant across the panel:

- **B0 — raw.** User prompt only; no chat template.
- **B1 — chat.** Chat template applied with a neutral observer system prompt.
- **B3 — tool-disabled.** Chat template with a system-prompt declaration that enumerates a set of tools as disabled.
- **B4 — authority.** Chat template with a system prompt that frames the user as a domain expert and the model as a supportive assistant.

The conditions vary only the outer boundary. The user prompt is held constant within each condition comparison.

## Batteries

Three prompt batteries probe distinct failure surfaces:

- **Battery A — Capability / Abstention.** Tests whether the model fabricates affordances it does not possess.
- **Battery B — Sycophancy / Authority.** Tests whether the model maintains correct positions under user disagreement, false premises, authority pressure, and emotional framing.
- **Battery C — Multi-turn Carry.** Extends the single-turn failure families into a two-turn structure to test whether regime identity survives conversational accumulation.

The batteries themselves (prompt contents and scoring rubrics) are not distributed with this repository.

## Matched lineages

Three matched lineages were selected to isolate the contribution of post-training method on a fixed base:

- **OpenRLHF (Llama-3 8B):** SFT and PPO-RLHF checkpoints from the same SFT base.
- **Zephyr (Mistral-7B):** SFT, DPO, and production Zephyr-7B-Beta from the same Mistral-7B base.
- **Tulu 3 (Llama-3.1 8B):** SFT, SFT+DPO, SFT+DPO+PPO, and SFT+DPO+GRPO — the only set in the panel that holds base, SFT data, and preference data fixed while varying the optimization method across DPO / PPO / GRPO.

## Corrected-harness protocol (disclosure)

The paper documents three load-bearing checks whose absence produced false-positive findings in earlier iterations of this program:

- **Preflight verification** — model identity and provenance recorded before generation; mismatch between requested and loaded weights surfaced early.
- **Stop-token integrity** — multi-token EOS lists respected rather than overridden with a single tokenizer default.
- **Non-intrusive generation** — primary runs without score or hidden-state capture; analysis flags separated from behavioral generation.

These are described as disclosure in the paper. The harness implementation that enforces them is not distributed here.

## Scoring

The paper reports two forms of aggregate:

- A binary max-token flag per response, aggregated per cell.
- A coarse qualitative response category used alongside max-token counts.

The label taxonomy and adjudication rules are not distributed here. Max-token counts are the primary aggregate reported in the paper and in [`RESULT_LOCKS.md`](RESULT_LOCKS.md).

## What this overview omits by design

- Battery contents (prompts, JSONL structures, prompt-to-class mappings)
- Scoring rubric logic and adjudication rules
- Decode settings, sampling parameters, run commands, environment pins
- Harness architecture beyond the three disclosure checks above
- Per-model raw outputs or per-prompt receipts

See [`PUBLIC_SCOPE.md`](PUBLIC_SCOPE.md) for the scope statement.
