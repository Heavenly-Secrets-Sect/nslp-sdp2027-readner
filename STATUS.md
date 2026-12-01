# STATUS: nslp-sdp2027-readner
Last updated: 2026-12-02. Update this file at the end of every working session. Research details: RESEARCH.md.

## Task
- NSLP-SDP 2027 READNER: https://nfdi4ds.github.io/nslp-sdp-2027/docs/readner_shared_task.html
- Platform: Codabench 18427. Registration is contradictory on the page: the terms box says no approval is needed, but "How to participate" says to wait for organizer approval before downloading the training ZIP.
- Data: Codabench Files tab (login needed): training ZIP 140 annotated READMEs, validation ZIP 20 annotated READMEs plus unlabeled copies, unlabeled test ZIP 40 READMEs; WebAnno TSV 3.3 with UTF-16 source offsets (convert to Unicode code points). Official test scoring is pending; the test inputs can already be downloaded.
- Metric: Exact-match micro-F1 ranks; partial-match micro-F1 (character-level BIO), precision and recall are also reported.
- Rules: Submit a zip with predictions.json (documents[].id, entities[].start/end/label; 0-based code points, end exclusive; every evaluation document id exactly once; overlapping and nested entities allowed). LLM and external-data rules not stated.
- Dates: System 4 Jan 2027 (Codabench); paper 11 Jan; notification 8 Feb; camera-ready 16 Feb. Double-blind. Workshop in Dublin, 11 May 2027 (in person).

## Current state
- Phase: Khởi động (not started; data now released)
- Not started: the user must register on Codabench and download the three ZIPs. Splits are 140 train / 20 validation / 40 test documents.
- Numbers: NERdME paper baselines are weak (exact F1: WORKSHOP 0, PROJECT 34, EVALMETRIC 45).

## Next step
- Register, download, then a unified encoder tagger with document-grouped CV on train+validation (160 documents).

## Open questions and unverified items
- Does registration need approval (page contradicts itself)? LLM and external-data rules.
