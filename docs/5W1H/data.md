# Data: READNER 2027

> Checked 2026-12-04 via the public Codabench API, Zenodo and GitHub. "Published" means publicly downloadable now; "N/A" means not released or not visible to us yet. Nothing is downloaded into this repo (`data/` is gitignored).

## Task data (CodaBench 18427, Files tab, login required)
| Item | Status | Detail |
|---|---|---|
| Training ZIP | Published (login) | 140 annotated READMEs, WebAnno TSV 3.3, UTF-16 offsets |
| Validation ZIP | Published (login) | 20 annotated READMEs + unlabeled copies |
| Test ZIP | Published (login, unlabeled) | 40 READMEs |
| Official test gold on CodaBench | N/A | official scoring pending |
| LLM / external-data rules | N/A | not stated on the task page |

## Platform
| Item | Status | Detail |
|---|---|---|
| CodaBench 18427 | Published | "READNER 2027"; API reports `registration_auto_approve = True` (the task page contradicts itself; the API suggests no manual approval) |
| Phase "System submissions" | Open | from 2026-10-19 00:00 UTC, no end date set; task page deadline 04/01/2027 |
| Submission format | Published | zip with `predictions.json`: `documents[].id`, `entities[].start/end/label`; 0-based code points, end exclusive; each evaluation id exactly once; nested allowed |

## Related public resources
| Item | Status | Source | Note |
|---|---|---|---|
| NERdME V1.1 dataset | Published | Zenodo record 17571420 (`NERdME_V1.1.zip`, 6.4 MB, CC BY 4.0, 2025-11-10) | Folders: `train` (140), `val` (20), `val_unlabeled` (20), **`test` (40, labeled)**, `test_unlabeled` (40) |
| NERdME annotation guidelines | Published | same Zenodo record (PDF) | Label definitions |
| NERdME code and data | Published | GitHub `chenzongxiong/nerdme` (`data/train`, `val`, `val_unlabeled`, `test_labeled`, `test_unlabeled`; fine-tuning and scoring scripts) | Baseline replication package |

**Test-gold leak risk (P0):** The public NERdME V1.1 has the same split sizes as READNER (140 / 20 / 40) and ships a **labeled** test folder. If the READNER test set is the NERdME test set, its gold labels are already public. Do not use NERdME test labels for training, tuning or checking. Ask the organizers in writing whether the 2027 test set is new; until then, train only on train + validation.

## Collection steps
1. Register on CodaBench 18427, download the three ZIPs into `data/`.
2. Convert UTF-16 offsets to Unicode code points (unit-tested; emoji shift later offsets).
3. Compare CodaBench test file ids with NERdME `test/` ids (ids only, never labels) to answer the leak question; record file hashes in `runs.csv`.
