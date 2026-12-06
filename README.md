# KFE-090: MLOps for a Safety-Critical Fusion Control Stack: Versioned Lineage, Gated Model Promotion, and Physics-Balanced Multi-GPU Training for a Compact Spherical-Tokamak Breeder

- **Paper:** [10.5281/zenodo.24546923](https://doi.org/10.5281/zenodo.24546923)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A machine-learning model that touches a nuclear plant must earn its authority the way any safety-critical software does, by passing an explicit, reproducible gate before it acts. This record formalises the machine-learning-operations layer of the Kronos control stack for the Hyperion compact spherical-tokamak breeder (I_p 9.66 MA, Q 3.076, P_fus 85.04 MW, negative triangularity -0.30, centrepost 16.84 T) around one organising principle: no model reaches control authority without reproducing the frozen physics anchors, bit-stably. The frozen-anchor gate is written as a conjunction of 19 pre-registered inequalities over an anchor-residual map; the reduced-order engine reproduces 19 of 19 anchors and an independent formal MMS/GCI/Sobol/PCMM verification suite clears the same 19 of 19, both bit-stable across three environments including a cold-reproduction environment built from the manifest alone. The training that produces gate-passing models is physics-balanced and bit-reproducible, with an adaptive loss balancer that prevents term collapse and a deterministic data-parallel multi-GPU update. Lineage is a content-addressed directed acyclic graph hardened into a signed, hash-chained ledger under a common sub-microsecond clock; a versioned data contract forces re-validation on any feature-schema change; and drift, canary and rollback are a sequential decision. The pipeline maps onto three physically-separated compute-and-trust domains so promotion is a physical crossing, with an AI-free bare-metal real-time tier. The gate-feeding components are each demonstrated to acceptance: a physics-loss-balanced equilibrium surrogate at RMS psi 0.139 percent and a 2877x speedup, a surrogate-accelerated Bayesian optimisation returning an ABC-calibrated confinement posterior H98 1.007 plus or minus 0.030 over 200 evaluations, and a learned ensemble estimator at area under the ROC 0.980. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim. Public baseline only: no financial, supply-chain, or intellectual-property content, and no economic quantity is computed anywhere.

## What is in this repository

| Path | Contents |
|---|---|
| [`mlops-for-a-safety-critical-fusion-control-stack-versioned.pdf`](mlops-for-a-safety-critical-fusion-control-stack-versioned.pdf) | The paper, print-clean PDF |
| [`mlops-for-a-safety-critical-fusion-control-stack-versioned.html`](mlops-for-a-safety-critical-fusion-control-stack-versioned.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-090%20%E2%80%94%20mlops-for-a-safety-critical-fusion-control-stack-versio/mlops-for-a-safety-critical-fusion-control-stack-versioned.html)) |
| [`KFE-090_package/`](KFE-090_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-090_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-090_LICENSE-DATA`](KFE-090_package/KFE-090_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-090_package
sh KFE-090_verify.sh       # check every file against its SHA-256 checksum
sh KFE-090_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-090_REPRODUCE.md`](KFE-090_package/KFE-090_REPRODUCE.md).
Provenance and validation: [`KFE-090_PROVENANCE.md`](KFE-090_package/KFE-090_PROVENANCE.md).
Field definitions: [`KFE-090_DATA_DICTIONARY.md`](KFE-090_package/KFE-090_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *MLOps for a Safety-Critical Fusion Control Stack: Versioned Lineage, Gated Model Promotion, and Physics-Balanced Multi-GPU Training for a Compact Spherical-Tokamak Breeder*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546923

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
