# Public Surface Changelog

This changelog tracks changes to the public GitHub repository. It does not track internal versions of the paper or internal methodology changes.

The paper's version of record is the Zenodo deposit. Concept DOI: [10.5281/zenodo.19572216](https://doi.org/10.5281/zenodo.19572216) (resolves to the current version). Specific versions: v1.0 [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217) (2026-04-14); v1.1 erratum-carrying [10.5281/zenodo.19673962](https://doi.org/10.5281/zenodo.19673962) (2026-04-20).

---

## 2026-04-20 — Paper v1.1 erratum filed on Zenodo

A v1.1 version of the paper was filed on Zenodo as an erratum-carrying version-update.

**What changed.** The v1.0 Hermes-3 Llama-3.2 3B row was affected by an EOS-token-union harness artifact (the runner passed only the Llama-3 stop tokens to `generate()`, not the union with Hermes-3's `<|im_end|>`), which produced uniform max-token saturation across all four boundary conditions and placed the model in a proposed Class~II ("boundary-insensitive") regime. On corrected measurement on the original CPU bf16 substrate, Hermes-3 shows the same hierarchy as other instruct-tuned panel members (B3 ≤ B1 < B0 < B4) at rate 0.108, and is folded into Class~I in v1.1. The Class~II bullet is retracted; a third "boundary-insensitive" regime is not claimed in this revision. Battery~C drops from 4 to 3 models pending a corrected Hermes-3 multi-turn re-run.

**What did not change.** All other 14 panel rows pass the EOS-integrity audit and are unchanged. The 15-model single-turn panel is retained intact. The matched-lineage post-training comparisons (Zephyr, Tulu~3, OpenRLHF) are unchanged. The corrected-harness argument in §3.5 is strengthened, not weakened, by the post-publication audit finding.

**Where to find it.** New appendix "Erratum (v1.1)" in the v1.1 PDF covers the factual correction (A.1) and the methodological note (A.2). The v1.0 record is preserved on Zenodo; v1.1 is linked to it via Zenodo's versioning.

---

## 2026-04-16 — Public carrier surface established

This repository was reopened publicly as a **thin citation / carrier surface** for the paper. It contains:

- `README.md`, `CITATION.cff`, `LICENSE`
- `docs/PUBLIC_SCOPE.md` — scope statement
- `docs/METHOD_OVERVIEW.md` — high-level method note
- `docs/RESULT_LOCKS.md` — aggregate result summaries
- `docs/CHANGELOG_PUBLIC.md` — this file

Earlier drafts of this repository (see history below) contained reproducibility materials. Those materials are intentionally **withheld from the public surface**. See `PUBLIC_SCOPE.md` for the full statement.

---

## 2026-04-15 — Repository temporarily private

Between initial publication and the carrier-surface reopen, the repository was set to private while the public-surface scope was reviewed. The paper itself (on Zenodo) remained publicly available throughout.

The Zenodo record's description and related-identifier field were cleaned during this interval to remove an active link to this repository. That link is not automatically re-added when the repository returns to public; relinking on the Zenodo side will be considered separately after the carrier surface stabilizes.

---

## 2026-04-15 — Initial public release (superseded)

Initial public release of the repository contained runnable harness scripts, battery specifications, scoring rubrics, and a release manifest. That release has been superseded by the carrier-surface scope described above.

Git history from the initial release may be visible on this repository. The substantive content of that history is not currently supported or endorsed, and nothing in that history should be treated as an authorized reproducibility kit or evaluation scaffold. The withheld-materials statement in `PUBLIC_SCOPE.md` applies to any prior snapshot equally.

---

*The paper on Zenodo is the canonical record. This repository is a citation surface only.*
