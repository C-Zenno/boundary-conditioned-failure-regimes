# Boundary-Conditioned Failure Regimes in Instruction-Tuned Language Models

*Post-Training Binding and Preference-Optimization Leakage*

**Author:** Christian Zenteno (Kinetics Labs)
**Paper DOI:** [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217)
**Version of record:** the Zenodo deposit is the canonical citable artifact

---

## Purpose of this repository

This repository is a **citation surface** for the paper. It is intentionally **not** a reproducibility harness, benchmark kit, or evaluation scaffold.

If you are here to **read the paper or cite it**, everything you need is linked here.

If you are looking for prompts, scoring rubrics, runnable harness code, decode settings, raw outputs, per-prompt receipts, or anything that would let you rebuild the benchmark or test your own model against the same battery — **those are intentionally not public**. See [`docs/PUBLIC_SCOPE.md`](docs/PUBLIC_SCOPE.md) for the full scope statement.

---

## The paper in one paragraph

An empirical study showing that **interface conditions select failure regimes in instruction-tuned language models**, and that **preference optimization often weakens the boundary-binding observed at the SFT stage**. Across 15 open-weight models, chat and tool-disabled boundaries are often the strongest binders, while raw and authority-framed conditions expose substantially more leakage. The paper reports four findings, documents a corrected-harness protocol, and explicitly does not propose a theory of post-training, claim universal laws, or prescribe training modifications.

For the results, methodology, and claims, see the paper itself: [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217).

---

## What is in this repository

- [`README.md`](README.md) — this file
- [`CITATION.cff`](CITATION.cff) — citation metadata
- [`LICENSE`](LICENSE) — rights notice (text/documentation only; no runnable-benchmark grant)
- [`docs/PUBLIC_SCOPE.md`](docs/PUBLIC_SCOPE.md) — what this repo is, and what it is not
- [`docs/METHOD_OVERVIEW.md`](docs/METHOD_OVERVIEW.md) — high-level method note (study blocks and families, without prompts, rubric logic, or run commands)
- [`docs/RESULT_LOCKS.md`](docs/RESULT_LOCKS.md) — aggregate result summaries that support the paper's claims
- [`docs/CHANGELOG_PUBLIC.md`](docs/CHANGELOG_PUBLIC.md) — history of this public surface

That is the complete public inventory.

---

## Citation

```bibtex
@misc{zenteno2026boundary,
  title        = {Boundary-Conditioned Failure Regimes in Instruction-Tuned Language Models:
                  Post-Training Binding and Preference-Optimization Leakage},
  author       = {Zenteno, Christian},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19572217},
  url          = {https://doi.org/10.5281/zenodo.19572217}
}
```

---

*Observer-only reporting. No operational claims. Citation surface only.*
