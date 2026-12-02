# Design Notebook — Andrea Dall'Ara

**Project:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Course:** CS5001 Senior Design (Fall 2026)  
**Responsibility:** Web App & API Gateway; sensor/drone/model integration  
**Team:** Andrea Dall'Ara, Bridget Trout, Cyrus Speicher, Dang Luu  
**Advisor:** Dr. Mohsen Rezayat  

## Week 1 — Project orientation and problem definition
 
**Entry status:** Reconstructed after the fact  
**Estimated time:** 3.0 hours

- **Work:** Reviewed the OMID specialty-crop monitoring problem and the intended combination of stationary readings, drone imagery, AI analysis, and a farmer-facing application. This is reconstructed from the later project scope; no contemporaneous Week 1 activity record was supplied.
- **Decision / rationale:** Treat the web app and gateway as an integration layer rather than embedding every model directly in the UI.
- **Blockers / uncertainty:** Needed a clear inventory of inherited code, hardware interfaces, and team ownership.
- **Evidence / cross-check:** D0 goal statement; sponsor/project overview.

## Week 2 — Existing stack and interface review

**Entry status:** Reconstructed after the fact  
**Estimated time:** 3.5 hours

- **Work:** Reconstructed early review of the inherited Flutter/Firebase and Python processing stack to understand how farm data could reach the dashboard. The exact work dates and time spent were not recorded.
- **Decision / rationale:** Favor reuse of Flutter, Firebase Authentication, Cloud Functions, Firestore, BigQuery, and existing Python services rather than introducing a new platform.
- **Blockers / uncertainty:** Some existing interfaces were documented at different levels of detail; the current drone data source was uncertain.
- **Evidence / cross-check:** D0 architecture rationale; later application inspection.

## Week 3 — User needs and data-scoping assumptions

**Entry status:** Reconstructed after the fact  
**Estimated time:** 4.0 hours

- **Work:** Reconstructed participation in framing farm monitoring stories and interface requirements. Tracked the need to distinguish records by organization, site, and zone so data from different vineyard areas could be displayed correctly.
- **Decision / rationale:** Use a consistent farm-location hierarchy across sensors, images, alerts, and future model outputs.
- **Blockers / uncertainty:** The required capture metadata and source of a drone image's zone assignment were not yet confirmed.
- **Evidence / cross-check:** Requirements baseline (later document); Trello data-contract card.

## Week 4 — Scope, responsibilities, and constraints

**Entry status:** Reconstructed after the fact  
**Estimated time:** 4.0 hours

- **Work:** Reviewed the team split and sponsor constraints: owned the web app/API gateway and shared integration while Bridget owned disease/pest work, Cyrus frost, and Dang yield. Examined constraints including reuse of existing equipment and the project budget ceiling.
- **Decision / rationale:** Maintain modular service boundaries and keep the shared interface understandable to all model workstreams.
- **Blockers / uncertainty:** Hardware and model teams had different readiness levels and not all upstream payloads were settled.
- **Evidence / cross-check:** September 18 project discussion; D0 component-responsibility table.

## Week 5 — Trello planning and downstream dependencies

**Entry status:** Reconstructed after the fact  
**Estimated time:** 3.5 hours

- **Work:** Reconstructed task breakdown of the Web App & Integration workstream: data pipeline, common contract, model registry, zone map, prediction logging, alert thresholds, and access review. Mapped dependencies on model and EE contributors.
- **Decision / rationale:** Separate immediate sensor functionality from pending drone/model integration and allow fixture-based development when real captures are unavailable.
- **Blockers / uncertainty:** No end-to-end drone imagery feed or common prediction record was verified.
- **Evidence / cross-check:** Vinovoltaics Trello export (cards 3, 31, 32, 4-7)

## Week 6 — D0 high-level architecture

**Entry status:** Reconstructed after the fact  
**Estimated time:** 5.0 hours

- **Work:** Developed/reviewed the D0 block and data-flow diagrams: stationary sensors and drone as external sources, web app/API gateway as the integration boundary, and frost/disease/pest/yield services behind I1-I6 interfaces. Recorded the rationale for a layered, client-server, pipeline-oriented design.
- **Decision / rationale:** Keep backend ingestion, model services, persistence, and dashboard concerns distinct; use explicit interface IDs and error paths.
- **Blockers / uncertainty:** Proposed interfaces exceeded the maturity of the actual drone/model implementations.
- **Evidence / cross-check:** D0_High_Level_Design.md; October 2-3 D0 discussion.

## Week 7 — D1 detailed contracts and algorithms

**Entry status:** Reconstructed after the fact  
**Estimated time:** 5.5 hours

- **Work:** Worked through D1 data models, interface payloads, failure handling, and component boundaries. Documented proposed contracts without presenting them as already deployed. Participated in coordinating weekly advisor/update logistics.
- **Decision / rationale:** Specify typed payloads, invalid/missing-data behavior, and a clear UI/backend separation before introducing additional sources.
- **Blockers / uncertainty:** Model endpoints and future drone payloads still required implementation/verification; D1 was a design specification rather than a deployment.
- **Evidence / cross-check:** D1_Detailed_Design(2).md; October 8-9 design discussion.

## Week 8 — Pipeline code inspection and schema gap

**Entry status:** Reconstructed after the fact  
**Estimated time:** 4.0 hours

- **Work:** Inspected the uploaded application, Raspberry Pi processing code, Arduino stationary-sensor sketch, and Flutter mobile dashboard. Identified that firebase_upload.py writes top-level captures without organizationId/siteId/zoneId and stores processed_urls/inference_urls, while the Flutter capture query is unfiltered and expects a url field. Confirmed sensor JSON already carries organization/site/zone metadata.
- **Decision / rationale:** Use the working sensor ingestion contract as the reference; require capture identity and location metadata before zone-specific visualization.
- **Blockers / uncertainty:** Could not establish whether an updated NVIDIA Jetson implementation existed; the available repository mainly showed an older Raspberry Pi pipeline.
- **Evidence / cross-check:** October 16 code-review conversations; application.zip, agrivolatics.zip, farm-sensor-new.ino.

## Week 9 — Local pipeline revisions and cloud access

**Entry status:** Reconstructed after the fact  
**Estimated time:** 3.5 hours

- **Work:** Made local, unpushed changes to the Raspberry Pi capture pipeline (exact changed functions are not documented in the provided record). Regained sign-in access to the project Google account through phone verification and added Cyrus's number. Continued checking the capture-schema tasks.
- **Decision / rationale:** Avoid treating unvalidated local changes as deployed; verify compatibility with the current drone uploader before relying on the pipeline.
- **Blockers / uncertainty:** Could not confirm the current Jetson-side implementation with its owner during this period; academic deadlines limited work time.
- **Evidence / cross-check:** October 23 update and Trello captures-schema checklist.

## Week 10 — Integration planning during exam-heavy period

**Approximate period:** Late October-early November 2026  
**Entry status:** Reconstructed after the fact  
**Estimated time:** 2.5 hours

- **Work:** Consolidated the capture-schema issue and revisited how future data should move through the Raspberry Pi/Jetson, cloud-processing, and Firestore/Flutter boundaries. No newly deployed implementation was evidenced for this week.
- **Decision / rationale:** Keep organizationId/siteId/zoneId as the agreed top-level capture fields and allow downstream testing with sample documents.
- **Blockers / uncertainty:** Limited available time because of multiple exams and a drone upload flow not yet ready for verification.
- **Evidence / cross-check:** Late-October/early-November weekly status discussion; Trello interim contract.

## Week 11 — Design reconciliation and model-output requirements

**Entry status:** Reconstructed after the fact  
**Estimated time:** 3.0 hours

- **Work:** Reconstructed review of API needs for timestamps, locations, prediction confidence, model version, images, and sensor context before formalizing the November design deliverables. There is no separate contemporaneous activity log for this week.
- **Decision / rationale:** A shared contract should support different model results without putting model-specific logic throughout Flutter.
- **Blockers / uncertainty:** Prediction schemas were not uniform; some downstream model services were still provisional or mocked.
- **Evidence / cross-check:** Trello common-API and model-registry tasks; November requirements/specification artifacts.

## Week 12 — Requirements/design records and EE coordination

**Entry status:** Reconstructed after the fact  
**Estimated time:** 4.5 hours

- **Work:** Worked with the updated requirements/design package and Gantt tracking. Met with Adam about drone/sensor data and confirmed that the new frost sensors were uploading and visible in the Flutter web app. Recorded the common API as in progress (20% in the November 13 Gantt).
- **Decision / rationale:** Treat the stationary sensor path as operational and coordinate the pending drone integration when the EE capture system begins sending data.
- **Blockers / uncertainty:** The drone owner did not yet have captures ready to upload, preventing live end-to-end testing.
- **Evidence / cross-check:** November 11 Requirements_Document.pdf; November 13 Gantt export and weekly update.

## Week 13 — Common API near implementation and presentation draft

**Entry status:** Reconstructed after the fact  
**Estimated time:** 6.0 hours

- **Work:** Continued the common API/data-contract design and reported progress increasing from 20% to about 65% in the November 20 Gantt update; implementation had not yet begun. Helped assemble the November 18 design-presentation materials and articulate the integration status and remaining dependencies.
- **Decision / rationale:** Define the capture shape and model metadata before wiring the first new drone writer; use simulated captures for contract testing.
- **Blockers / uncertainty:** No live drone captures were available; confidence, modelVersion, and image-location mapping still required implementation and testing.
- **Evidence / cross-check:** November 18 draft deck; November 20 Gantt update and script.

## Week 14 — Presentation coordination and final design handoff

**Entry status:** Reconstructed after the fact  
**Estimated time:** 6.5 hours

- **Work:** Prepared the presentation run sheet with slide ownership, handoffs, and anticipated questions; reviewed another team's recorded presentation (TechniView). Began organizing the final design notebook and individual assessment. This entry includes work through December 2; recorded rehearsal times and advisor feedback were not provided.
- **Decision / rationale:** Record remaining uncertainties explicitly so the spring implementation team does not mistake a planned workflow for a tested deployment.
- **Blockers / uncertainty:** No verified full-group rehearsal measurements, approved advisor feedback, or deployed drone pipeline in the available evidence; final repository reconciliation remains pending.
- **Evidence / cross-check:** Run_Sheet.md prepared November 25; November 27 peer-review request;

## Total hours

**58.5 estimated hours across Weeks 1-15.** This total is a retrospective working estimate.

## Semester summary and reflection

My primary responsibility was to connect the hardware and AI workstreams to a usable Flutter/Firebase application rather than train each model independently. The biggest technical lesson was that working individual components do not guarantee a coherent end-to-end system: the sensor records already included farm location identifiers, while the older image-capture writer did not, and the dashboard expected a different image field. I helped define an interim capture contract, coordinated with the hardware side, verified that the new frost readings were visible in the app, and advanced the common data-contract design toward implementation. I would next turn that contract into fixtures and validation tests, confirm the Jetson upload source of zone identity, and record deployment and testing evidence. The stationary path is functioning, but the drone integration and several model outputs were not yet field-verified as of this notebook.