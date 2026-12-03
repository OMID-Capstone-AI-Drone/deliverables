# Design Notebook — Cyrus Speicher
**Course:** CS 5001: Senior Design | Fall 2026  
**Project:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Role:** Frost Prediction & Alert Engine Lead 

---

## Week 1 (Aug. 31 – Sep. 4) `[Reconstructed]`
* **Worked on:** Reviewed syllabus and OMID USA capstone overview; completed **A1** (`Biographies/Speicher_Bio.md`).
* **Decisions:** Aligned my profile with backend engineering and sensor-analytics modeling.
* **Hours:** 2.5
* **Blockers:** Interdisciplinary team rosters and legacy repo access were not yet finalized.

## Week 2 (Sep. 7 – Sep. 11) `[Reconstructed]`
* **Worked on:** Formed CS team, contributed to **A2** (Project Description, `team_contract.md`), and initialized the deliverables repo.
* **Decisions:** Claimed ownership of the Frost Prediction Engine (rule-based and AI models).
* **Hours:** 3.0
* **Blockers:** No visibility yet into the legacy codebase or ECE sensor specs.

## Week 3 (Sep. 14 – Sep. 18) `[Reconstructed]`
* **Worked on:** Confirmed advisor/sponsor and authored frost operational/economic constraints for **A3** (`constraints_essay.md`).
* **Decisions:** Scoped frost models to $0 recurring cloud GPU cost and bud/shoot-zone temperature targeting.
* **Hours:** 3.0
* **Blockers:** Stationary sensor power budgets and final wind/leaf-wetness specs were pending from ECE.

## Week 4 (Sep. 21 – Sep. 25) `[Reconstructed]`
* **Worked on:** Drafted frost user stories and acceptance criteria (`US-01`, `AC-01.2`) for **A4** (`User_Stories.md`).
* **Decisions:** Required farmer-configurable zone thresholds and stale-sensor protections rather than hardcoded cutoffs.
* **Hours:** 3.5
* **Blockers:** Needed alignment on how zone threshold updates persist to the frost engine.

## Week 5 (Sep. 28 – Oct. 2) `[Reconstructed]`
* **Worked on:** Finalized **A4** and authored Frost Engine boundaries/interface `I3` in **A5** (`D0_High_Level_Design.md`). Set up local dev environment per `developer-handbook`, reviewed `Updated_Frost_Alert_Rules.pdf`, and audited `features.py` dew-point math.
* **Decisions:** Routed all sensor telemetry through the API Gateway (`I3`) to isolate internal modules (`SEC-1`).
* **Hours:** 4.5
* **Blockers:** `frostEngine` folder (`applications\functions\lib`) was missing/inaccessible in the repo; needed access from Hoang (Grad CS Team Lead).

## Week 6 (Oct. 5 – Oct. 9)
* **Worked on:** Reviewed teammates' **A6** (`D1_Detailed_Design.md`). Updated the AI frost model to log confidence and training loss for future comparison against the rule engine. Attended Dylan's (Previous AI Frost Lead) handoff meeting (Oct. 9) and gained access to `frostEngine` and WIP alert rules.
* **Decisions:** Tracked AI confidence and training loss alongside deterministic rules to support a Rule-vs-AI study.
* **Hours:** 4.5
* **Blockers:** Parts of the legacy AI frost codebase lacked comments/documentation, requiring Dylan's (Previous AI Frost Lead) walkthrough.

## Week 7 (Oct. 12 – Oct. 16)
* **Worked on:** Authored the Frost ER diagram, 6-level State Machine (with error paths), edge cases, and `Peer_Review_Notes.md` (`PR-01`) for **A7** (`D2_Detailed_Design.md`). Implemented rule-based frost transition logging and transition notification dispatch.
* **Decisions:** Added alert cooldown/level-change gating and a degraded alert state (`PR-01`) so stale/dead sensors never downgrade active freeze warnings.
* **Hours:** 5.5
* **Blockers:** Reliably detecting dead sensors during active frost events without triggering false downgrades or duplicate alerts.

## Week 8 (Oct. 19 – Oct. 23)
* **Worked on:** Built automated alert formatting and Firebase Cloud Messaging (FCM) across rule levels, added a 15-minute sensor staleness sweeper, and created an authenticated test-trigger endpoint to simulate telemetry. Gained BigQuery access via restored Google account MFA.
* **Decisions:** Built an authenticated test-trigger endpoint so all 6 alert levels can be tested without waiting for a real freeze.
* **Hours:** 5.0
* **Blockers:** Newly unlocked BigQuery data required auditing the PyTorch training loop against real Cincinnati frost/candle events.

## Week 9 (Oct. 26 – Oct. 30)
* **Worked on:** Completed **A8** (`Tasklist.md`, `Planning/Plan.md` — Frost tasks T6–T10, 199 PERT hrs) and **A9** (`Requirements_Document.md`, `Technical_Specification.md` — `R-F1`–`R-F5`, `I3`). Fixed expired Firestore `predEnd` window (Sept. 29 → next June) that had paused the AI predictor, and planned raw dew-point/spread features.
* **Decisions:** Planned automated dynamic version hashing for the AI model so feature changes do not crash against old weights.
* **Hours:** 5.5
* **Blockers:** Paused predictions since Sept. 29 left no recent 6-hour matured forecasts to train on; tight 2-day turnaround between A8 and A9.

## Week 10 (Nov. 2 – Nov. 6)
* **Worked on:** Drafted Frost verification tests (`TC-03`–`TC-10`) for **A10** (`Planning/Test_Plan.md`). Audited the AI frost model on BigQuery data, finding dew-point spread cut false alarms by ~10% and shrinking parameters from ~1,361,409 to ~1,249 would be the largest improvement.
* **Decisions:** Prioritized reducing the AI network to ~1,249 parameters alongside dew-point spread features to stop memorization.
* **Hours:** 4.5
* **Blockers:** Severe overfitting in the legacy ~1.36M-parameter AI model caused it to memorize training data rather than generalize.

## Week 11 (Nov. 9 – Nov. 13)
* **Worked on:** Contributed frost safety and responsible-AI sections to **A11** (`Ethics_Statement.md`, `NOTICE.md`). Implemented the smaller-parameter AI frost model and tested it against last spring's BigQuery frost season data.
* **Decisions:** Kept the AI frost model advisory alongside the rule engine until missed-window and false-alarm rates are validated.
* **Hours:** 4.5
* **Blockers:** Balancing fewer missed frost windows against fewer false alerts compared to the legacy model.

## Week 12 (Nov. 16 – Nov. 20)
* **Worked on:** Completed **A12/A13** (`OMID_CSDESIGN_Presentation.pdf`, `advisor_feedback.md`, oral presentation, recorded video, peer reviews). Finished main AI frost model changes, began reviewing the rule-based event-replay tool (`T9`).
* **Decisions:** Held off on opening the AI model PR and updating the Cloud Run Job until newly spotted training edge cases are verified.
* **Hours:** 5.0
* **Blockers:** Potential issues in the revised AI model requiring extra testing to ensure proper training and no missed frost events.

## Week 13 (Nov. 23 – Nov. 27)
* **Worked on:** Investigated revised AI model training edge cases ahead of PR/Cloud Run deployment and outlined the BigQuery event-replay harness (`T9`) around Thanksgiving Break (Nov. 26–29).
* **Decisions:** Designed the event-replay tool to run historical BigQuery sequences offline through `rules.js`.
* **Hours:** 2.5
* **Blockers:** Thanksgiving holiday recess

## Week 14 (Nov. 30 – Dec. 4)
* **Worked on:** Completed **A14** by assembling the 10-section Final Design Report (`README.md`), verifying Frost traceability (`R-F1`–`R-F5` → `TC-03`–`TC-10`), compiling this design notebook, and exporting final PDFs.
* **Decisions:** Linked all D0–D2, spec, test, and meeting artifacts one click away in `README.md` for January sprint handoff.
* **Hours:** 3.5
* **Blockers:** Finalizing individual Section 7 self-assessments and team PDF exports before submission.

---

## Total Hours & Summary

**Total Hours:** 57.0 hours

Across the 14 weeks of CS 5001, I logged 57.0 hours completing both the course design deliverables (A1–A14) and early engineering work for the OMID Frost Prediction Engine. On the design side, I authored the D2 Frost ER diagram, 6-level State Machine, edge cases, formal requirements (`R-F1`–`R-F5`), test cases (`TC-03`–`TC-10`), and Tasks T6–T10. On the implementation side, I built FCM alert formatting, transition logging, a 15-minute sensor staleness sweeper, and a test-trigger endpoint, while fixing the AI predictor's expired Firestore window and refactoring the overfitted about 1.36M-parameter model down to about 1,249 parameters with dew-point spread features (about 10% false-alarm reduction) ahead of CS 5002 validation.
