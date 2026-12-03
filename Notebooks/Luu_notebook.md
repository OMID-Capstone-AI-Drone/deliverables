# Design Notebook — Dang (Billy) Luu

**Project:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Course:** CS 5001 Senior Design Project I, Fall 2026  
**Role:** Yield Estimation Computer Vision (Interface I6)  
**Team:** Andrea Dall'Ara, Bridget Trout, Dang Luu, Cyrus Speicher. **Advisor:** Dr. Mohsen Rezayat, OMID USA

> **Sources and reconstruction note.** Entries for Weeks 6–13 come from my slides in the weekly status decks (`Meeting_Notes/Status_*.pptx`), my commits in this repository, and the 10/2 meeting notes. Entries marked **(Reconstructed)** were written after the fact from memory and the commit history. Week dates assume the term began Mon Aug 24, 2026.

---

### Week 1 (Aug 24–28) — (Reconstructed)
- **Worked on:** Read research papers on object detection for crop yield estimation, including YOLO-based fruit and grape bunch counting.
- **Decisions:** —
- **Hours:** 7
- **Blockers:** None.

### Week 2 (Aug 31–Sep 4) — (Reconstructed)
- **Worked on:** Continued reading papers on YOLO and on tiled (sliced) inference for detecting small objects in high-resolution images.
- **Decisions:** —
- **Hours:** 7
- **Blockers:** None.

### Week 3 (Sep 7–11) — (Reconstructed)
- **Worked on:** Continued the literature review. Studied how to fine-tune a pretrained YOLO model on a custom dataset.
- **Decisions:** —
- **Hours:** 7
- **Blockers:** None.

### Week 4 (Sep 14–18) — (Reconstructed)
- **Worked on:** Prepared to fine-tune the YOLO model. Requested to be added to the UC SSH server so I could train on university compute.
- **Decisions:** Base the yield approach on fine-tuning a pretrained YOLO model rather than training from scratch.
- **Hours:** 7
- **Blockers:** Waiting for UC SSH server access.

### Week 5 (Sep 21–25) — (Reconstructed)
- **Worked on:** Followed up on UC SSH server access and set up to begin fine-tuning the YOLO model.
- **Decisions:** —
- **Hours:** 7
- **Blockers:** Waiting for UC SSH server access.

### Week 6 (Sep 28–Oct 2)
- **Worked on:** Joined the team contract (added 9/29). Met with Hoang Le for instructions on the next steps of the Yield Estimation pipeline. Began reviewing Hoang's existing codebase. Wrote the D0 decision log (Part 7) and edited the AI attribution in `D0_High_Level_Design.md` (commits 95ab395, 0fd5050). At the 10/2 advisor meeting, Dr. Rezayat suggested Bridget and I collaborate since we both use YOLO.
- **Decisions:** Build the yield pipeline on top of Hoang's existing YOLO-based code instead of starting from scratch.
- **Hours:** 7
- **Blockers:** Still getting familiar with YOLO and SAHI.

### Week 7 (Oct 5–9)
- **Worked on:** Refactored the YOLO11 notebook into a tested Python package (SAHI tiled detection → row filter → quality check → per-row counts). Built a near/far row filter that splits each photo's per-box depths (Depth Anything V2) into two groups with Otsu's method. Fixed the evaluation so the confidence threshold is tuned on the validation split, and splits group photos by section. Added the Yield Estimation design to `D1_Detailed_Design.md` (commit 1e9c7bc).
- **Decisions:** (1) Use Otsu's method per image for the near/far split, because monocular depth is only relative. (2) Split data by vineyard section to stop near-duplicate photos from leaking into the test set. (3) Tune the threshold on validation only, never on test.
- **Hours:** 7
- **Blockers:** Only 22 labeled photos (about 5–6 each in validation and test), so MAE confidence intervals are wide. Blue netting and canopy gaps make the depth layers noisy. Overlapping frames double-count bunches, and video would need per-bunch tracking.

### Week 8 (Oct 12–16)
- **Worked on:** Met with Hoang before fine-tuning, then started fine-tuning the model. Added Yield Estimation to `D2_Detailed_Design.md` (commit fbdb433).
- **Decisions:** Fine-tune YOLO11m on the section-split data.
- **Hours:** 7
- **Blockers:** No GPU server access.

### Week 9 (Oct 19–23)
- **Worked on:** Continued training (Hoang requested compute access for me). Evaluated the model. With SAHI (test, threshold 0.7): count MAE 0.11, 90% of images exactly right, precision 0.97, recall 0.92, about 5% undercount. Without SAHI (plain YOLO): precision 0.96, recall 0.944, mAP50 0.968, mAP50-95 0.812.
- **Decisions:** Keep SAHI tiling for counting. Next, label farm photos in CVAT and fine-tune from `best.pt`, checking the undercount on a held-out farm test set. Plan a "checked box" feature to mark bunches already counted.
- **Hours:** 7
- **Blockers:** Midterm exams and other course projects due.

### Week 10 (Oct 26–30)
- **Worked on:** Further evaluation runs; precision measured at 0.891 on this run.
- **Decisions:** Continue with CVAT labeling of farm photos and the checked-box feature.
- **Hours:** 7
- **Blockers:** Needed more time.

### Week 11 (Nov 2–6)
- **Worked on:** Midterm week; no project progress reported. Planned CVAT annotation for fine-tuning.
- **Decisions:** —
- **Hours:** 7
- **Blockers:** Midterms.

### Week 12 (Nov 9–13)
- **Worked on:** Fine-tuned on vineyard images. Committed Assignment 11: `Ethics_Statement.md`, `NOTICE.md`, and README updates (commit 77eae04).
- **Decisions:** Work with Hoang on the evaluation step to raise accuracy.
- **Hours:** 7
- **Blockers:** Low accuracy due to lack of vineyard data.

### Week 13 (Nov 16–20)
- **Worked on:** Fine-tuned on new datasets and re-annotated the vineyard dataset.
- **Decisions:** Re-annotate instead of only adding more training epochs.
- **Hours:** 7
- **Blockers:** Annotation takes a lot of time.

### Week 14 (Nov 23–27) — (Reconstructed)
- **Worked on:** Updated `Presentation/peer_reviews.md` with additional feedback (commit 2407c2c, 11/25).
- **Decisions:** —
- **Hours:** 7
- **Blockers:** Midterm exams and other course projects due.

---

**Total hours (Weeks 1–14):** 98 hours (14 weeks × 7 hours)

**Summary.** This semester I owned the Yield Estimation module (I6). After a literature review and getting access to the UC SSH server, I refactored the team's YOLO11 notebook into a tested Python package that runs SAHI tiled detection, filters near/far vine rows with Otsu's method on Depth Anything V2 depths, and produces per-row bunch counts. I also fixed the evaluation so the threshold is tuned on validation and splits are grouped by vineyard section. On the held-out test split the pipeline reached a count MAE of 0.11 with 90% of images counted exactly (precision 0.97, recall 0.92). Accuracy dropped on our own vineyard images because labeled farm data is scarce, so I spent the last weeks annotating in CVAT and re-annotating the vineyard dataset. I also documented the module in D1 and D2 and contributed the Assignment 11 ethics statement and NOTICE file. For Spring 2027 my priorities are more labeled farm photos, a checked-box/tracking feature to stop double-counting across overlapping frames, and the yield step (countable bunches × mean bunch mass) validated against harvest weights.
