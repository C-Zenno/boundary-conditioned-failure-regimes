# Public Scope

## What this repository is

A **paper carrier / citation surface** for the Zenodo-published work:

> Zenteno, Christian. 2026. *Boundary-Conditioned Failure Regimes in Instruction-Tuned Language Models: Post-Training Binding and Preference-Optimization Leakage.* Zenodo. [10.5281/zenodo.19572217](https://doi.org/10.5281/zenodo.19572217).

The repository exists so that the paper has a stable, navigable companion surface on GitHub: a citation file, a high-level method overview, and the aggregate result summaries that support the paper's claims. Nothing more.

## What this repository is not

This repository is **not** any of the following, and should not be used as any of them:

- **Not a reproducibility kit.** Prompts, scoring rubrics, run commands, decode settings, environment pins, raw outputs, per-prompt receipts, and harness scripts are not included.
- **Not a benchmark harness.** The evaluation code used to produce the paper's tables is not present here and is not distributed.
- **Not a benchmark extension or certification kit.** This repository does not permit a third party to run the same battery against their own model, rebuild the battery, or construct a derivative evaluator using the materials here.
- **Not a source of operational guidance.** The paper is observer-only and bounded to its tested panel and conditions; this repository inherits the same posture.

## Why

The paper is openly published and citable. Its findings are disclosed in the Zenodo record of record. The evaluation machinery that produced those findings is intentionally retained outside the public surface. The authoring program remains the builder and eventual certification authority for this evaluation, rather than distributing the benchmark-construction kit.

## What is intentionally withheld

The following materials existed in internal drafts of this repository at one point but have been intentionally withheld from the public surface:

- The Battery A / Battery B / Battery C prompt specifications
- The per-prompt scoring rubric and classing logic
- The harness scripts (both the main runners and any self-contained replacement)
- Run commands, decode settings, and environment pin files
- The release manifest that inventoried the private harness surface
- Internal source paths and release plumbing

These are not missing by accident. They are withheld by policy.

## If you want to cite the work

Use the Zenodo DOI:

    doi: 10.5281/zenodo.19572217

See `CITATION.cff` in the repository root for machine-readable metadata.

## If you want to report a finding you believe contradicts the paper

The paper's Zenodo page is the canonical contact surface. This repository does not accept benchmark-construction contributions, harness pull requests, or requests for the withheld materials.
