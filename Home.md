# Criteria-governed LLM decision workflows — guide for reviewers

Research artefact for «Criteria-Governed LLM Decision Workflows: An Auditable Architecture and Experimental Evaluation in a Production University Platform» (submitted to MDPI *Machine Learning and Knowledge Extraction*).

**Archived version:** https://doi.org/10.5281/zenodo.23698101 (v1.0-make) · all versions: https://doi.org/10.5281/zenodo.23698100

## Where each result of the paper comes from
| Paper | Folder | Command |
|---|---|---|
| Table 8, Figure 5 (governance ablation C1–C5) | `experiments/ablation/` | `npx tsx --tsconfig tsconfig.json ablation_replay.ts frozen_<model>.json out.json`, then `python ablation_stats.py ablation_*.json` |
| Confirmatory held-out set | `experiments/ablation/freeze_holdout2.ts`, `frozen_h2_*.json` | chronology in `ablation_freeze.sha256` |
| Contract and card experiments (Tables 4–7) | `experiments/contracts/`, `experiments/business_cards/` | `holdout_an.py`, `stability.py` |
| Public essay benchmark (Tables 9–10) | `experiments/ellipse/` | see the main README |
| Cost per correct routing (Section 6.6) | `experiments/ablation/cost_evidence_2710.json` | — |
| Operator (Section 3) | `src/decision-ledger.ts`, `src/jrd-extract.ts`, `src/card-ocr.ts` | — |

## Integrity checks
1. Every file is listed with SHA-256 in `MANIFEST.json`; line endings are fixed to LF by `.gitattributes`, so checksums verify on Windows, Linux and macOS.
2. The offline replay needs no API key: stubs replace the model, database and file parsers. It reproduces all four stored ablation result files byte for byte.
3. `ablation_freeze.sha256` records when the operator was frozen (UTC) and that the confirmatory generator was written afterwards.

## Not included
Production records of the university (personal data) and the production model adapter. Stage 1 of the ablation (model calls) is therefore not re-executable; its outputs are stored.

## Questions
Open an issue with the «Reproducibility question» template.