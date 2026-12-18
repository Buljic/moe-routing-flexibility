# How Flexible Is Mixture-of-Experts Routing? Feasibility, Complexity, and Empirical Limits

Preprint version 1.4.1 and Technical Supplement (version 1.4.1).

- arXiv: <https://arxiv.org/abs/2612.28906>
- Zenodo DOI: <https://doi.org/10.5281/zenodo.25340424>
- arXiv DOI: <https://doi.org/10.48550/arXiv.2612.28906>

## What this is

This theory and measurement preprint studies how much freedom a mixture-of-experts (MoE) model
has to change expert routing without significantly changing its output, and what that freedom
implies for load balancing under expert parallelism. It combines three theoretical results, an
offline OLMoE-1B-7B measurement audit, and descriptive analytical simulator evidence. It makes no
throughput, tail-latency, production-speedup, or deployability claim.

## Contents

| Path | Description |
|---|---|
| `paper.pdf` | Main paper, 15 pages, 7 figures |
| `supplement.pdf` | Technical Supplement, 54 pages: full proofs, detailed tables, and reproducibility inventory |
| `source/` | LaTeX source of both PDFs and the seven figure PDFs |
| `README.md` | This file |
| `CITATION.cff` | Citation metadata for this release |
| `LICENSE` | Creative Commons Attribution 4.0 International legal code |

## What is not included

Code, saved verification records, model weights, and caches are not part of this public release.
The Technical Supplement names the scripts and saved records used for provenance and documents
which restricted or large intermediate inputs can be reconstructed from pinned public sources.
The release excludes checkpoints, raw weights, caches, and outputs affected by the candidate-tiling
defect described in the supplement.

## Scope notes

- The joint TV-verified replay result is a same-cohort in-sample replay result, not a result on
  unseen workloads.
- The analytical simulator shows little load-balancing relief; at loose tolerance a random-swap
  control matches the filter, so causality is unresolved.
- The post-hoc adaptation pilot is withdrawn because of a candidate-tiling defect; a corrected
  protocol remains future work.

## Citation

See `CITATION.cff`. Please cite the arXiv record and the Zenodo DOI when using the paper or
supplement:

> Imad Buljić. "How Flexible Is Mixture-of-Experts Routing? Feasibility, Complexity, and Empirical
> Limits." arXiv:2612.28906, 2026. Zenodo DOI: 10.5281/zenodo.25340424.

## License

The paper, Technical Supplement, and figures are released under the Creative Commons Attribution
4.0 International license (`CC BY 4.0`). See `LICENSE`.
