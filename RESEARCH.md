# RESEARCH: nslp-sdp2027-readner
Last updated: 2026-12-02. Not imported by CLAUDE.md (long): read it when planning a cycle. Items marked [U] are unverified.

## Verified facts (Codabench 18427, read 2026-12-02)
- Exact-match micro-F1 ranks (partial-match micro-F1, precision and recall also reported). Training ZIP 140 READMEs, validation ZIP 20 (labeled + unlabeled copies), unlabeled test ZIP 40 READMEs (downloadable now; official scoring pending), all WebAnno TSV 3.3 with UTF-16 offsets (convert to Unicode code points; emoji shift later offsets). Submit predictions.json in a zip, every evaluation document id exactly once. Registration is contradictory on the page: the terms box says no approval, "How to participate" says to wait for organizer approval before downloading. System deadline 4 Jan 2027; paper 11 Jan.
## Prior work (researcher report)
NERdME (arxiv 2603.05750, WWW'26; arxiv 2408.08698 is the NFDI4DS ontology poster, not NERdME): 200 READMEs (Papers with Code), 10,691 spans (4,328 unique), 70/10/20 by document, nested spans allowed (e.g. a dataset name inside a URL), alpha 0.70; SOFTWARE 4,332, DATASET 1,596, PUBLICATION 1,461, EVALMETRIC 604, ONTOLOGY 112, WORKSHOP 79. Baselines are character-level, one SciBERT/RoBERTa model per type (best exact/partial F1): Publication 82.1/90.2, ProgLang 80.0/82.7, License 78.4/86.6, Ontology 73.1/79.4, Software 72.5/77.3, Dataset 63.9/69.9, Conference 58.4/82.3, EvalMetric 44.8/60.2, Project 34.2/47.4, Workshop 0.0/13.3; zero-shot LLMs are lower except on License and Project; boundaries are the main error. Code/data: github.com/chenzongxiong/nerdme, zenodo.org/records/17571420.
## Candidate methods (estimates on 2xT4 [U])
1. SciBERT/DeBERTa token classifier with nesting heads (per-type or layered BIO) plus markdown-segment features (code, link text, URL, badge, heading): 8-12 GPU-h. Backup: the paper's per-type SciBERT recipe.
2. Span-based (biaffine or PL-Marker style) for native nesting: 10-15 GPU-h.
3. LoRA 7B with BIO or JSON output: 20-30 GPU-h (stronger on Project and Software, boundary risk).
4. Gazetteers (SPDX licenses, Linguist languages, venue lists), BibTeX and badge rules, plus an LLM verifier for weak types (Project, EvalMetric, Workshop): ~10 GPU-h.
## First cycle and kill criterion
5-fold CV grouped by README on train+validation (160 documents), fold seeds frozen; keep the offset converter unit-tested. Kill the LLM line if it does not beat method 1 by more than 1 SD on exact micro-F1.
## Risks
Tiny test (40 READMEs, high variance); Workshop near 0; offset bugs; paper deadline 11 Jan.
