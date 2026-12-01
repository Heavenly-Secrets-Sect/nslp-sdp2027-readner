# STATUS: nslp-sdp2027-readner
Last updated: 2026-12-02. Update this file at the end of every working session.

## Task
- NSLP-SDP 2027 READNER: https://nfdi4ds.github.io/nslp-sdp-2027/docs/readner_shared_task.html
- Platform: Codabench 18427 (no approval needed)
- Data: 140 annotated READMEs (NERdME, WebAnno TSV 3.3, offsets UTF-16) in the Codabench Files tab (login needed). Ten types: CONFERENCE, DATASET, EVALMETRIC, LICENSE, ONTOLOGY, PROGLANG, PROJECT, PUBLICATION, SOFTWARE, WORKSHOP.
- Metric: Exact-match micro-F1 ranks; partial-match micro-F1, precision and recall are also reported.
- Rules: Submit a zip with predictions.json (0-based Unicode code-point offsets, end exclusive; every evaluation document id exactly once). LLM/external-data rules not stated.
- Dates: System 4 Jan 2027; paper 11 Jan; notification 8 Feb; camera-ready 16 Feb. Double-blind: no repo URL or author names in the submission. Workshop in Dublin, 11 May 2027 (in person).

## Current state
- Phase: Khởi động (not started)
- Not started. Cheapest NSLP task (~8-12 GPU-h).
- Numbers: NERdME paper baselines are weak (e.g. exact F1: WORKSHOP 0, PROJECT 34, EVALMETRIC 45).

## Next step
- User registers and downloads the 140 training documents; then a unified encoder tagger with document-grouped CV.

## Open questions and unverified items
- Split and test size; LLM rules.
