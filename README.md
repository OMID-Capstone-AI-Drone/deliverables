# OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System
**CS 5001: Senior Design Project I — Final Design Report**  
**University of Cincinnati | Fall 2026**

## Table of Contents
1. [Team Names, Advisor, and Project Abstract](#1-team-names-advisor-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names, Advisor, and Project Abstract

* **Team Members:**
  * **Andrea Dall'Ara** — Web App, API Gateway & Systems Integration
  * **Bridget Trout** — Disease & Pest Computer Vision
  * **Dang Luu** — Yield Estimation Computer Vision
  * **Cyrus Speicher** — Frost Prediction Engine
* **Advisor:** Dr. Mohsen Rezayat, OMID USA

### Project Abstract
OMID combines stationary vineyard sensor telemetry and drone imagery into a unified web platform for smallholder farmers. Using a 6-level Frost Prediction State Machine and AI-based model, Vision Transformer disease screening, pest detection, and YOLO11-SAHI bunch counting, it delivers real-time frost alerts, crop health maps, yield estimates, and BigQuery research exports.

## 2. Project Description

Smallholder vineyard managers face severe crop losses from sudden spring frosts, fungal diseases, invasive pests, and unpredictable harvests, yet commercial precision-agriculture platforms are often prohibitively expensive. Sponsored by **OMID USA** (a non-profit organization), the OMID system is an interdisciplinary capstone effort spanning Computer Science (CS), Electrical & Computer Engineering (ECE), and Mechanical & Materials Engineering (ME) at the University of Cincinnati, targeting a local vineyard on the West Side of Cincinnati.

The CS software platform integrates hardware supplied by our ECE/ME partner teams—stationary field sensor boxes and a multispectral/RGB drone—into a single, affordable cloud-backed web application. The system ingests timestamped environmental telemetry (air temperature at the bud/shoot zone, relative humidity, wind speed, leaf wetness, soil temperature, and soil moisture) alongside drone imagery. It processes these inputs through four specialized internal modules to generate actionable SMS/email frost alerts, disease and pest localization maps, automated grape bunch counts with yield estimates, and structured BigQuery historical exports for long-term agricultural planning and research.

### Linked Planning & Background Documents
* [Team Contract](team_contract.md)
* [Design Constraints Essay](constraints_essay.md)

## 3. User Stories and Design Diagrams

### Linked Design & Specification Documents
* [User Stories and Acceptance Criteria](User_Stories.md)
* [D0: High-Level System Design](Design_Diagrams/D0_High_Level_Design.md)
* [D1: Detailed System Design (Part 1)](Design_Diagrams/D1_Detailed_Design.md)
* [D2: Detailed System Design (Part 2)](Design_Diagrams/D2_Detailed_Design.md)
* [Peer Design Review Notes](Design_Diagrams/Peer_Review_Notes.md)
* [Requirements Document](Requirements_Document.md)
* [Technical Specification](Technical_Specification.md)
* [Test and Validation Plan](Planning/Test_Plan.md)

### User Stories Summary
* **US-01:** As a vineyard manager, I want to configure zone-specific frost thresholds and receive timely alerts when stationary sensor telemetry indicates freeze risk, so I can protect sensitive buds and shoots.
* **US-02:** As a farmer, I want to upload drone imagery tagged by field and capture date to generate disease and pest risk maps, so I can target treatments without manual scouting.
* **US-03:** As a system administrator or farmer, I want role-based authentication (RBAC) enforced on all endpoints, so farm telemetry and yield data remain private and secure.
* **US-04:** As a vineyard manager, I want automated grape bunch counts and estimated harvest yields per row/section, so I can plan labor and harvest logistics accurately.
* **US-05:** As an agricultural researcher, I want to export historical sensor telemetry and yield records from BigQuery in CSV format, so I can analyze seasonal trends.

### D0: High-Level Architecture (Block Diagram)

**Project Title:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Goal Statement:** Help crop farmers make timely, informed decisions by combining stationary sensor readings and drone imagery to assess frost, disease, and pest risks, estimate crop yield, and provide organized records for planning and research.

```mermaid
graph TD
    subgraph Legend
        direction LR
        L1[External Hardware]:::external
        L2[Internal Core System]:::internal
        L3[Internal AI Module]:::ai
        L1 -. Data Feed .-> L2
        L2 -- Interface ID --> L3
    end

    Drone[Drone & Multispectral Camera]:::external
    Sensors[Stationary Sensor Boxes]:::external
    WebApp[Web App & API Gateway\nAuth & Integration]:::internal
    Frost[Frost Prediction Engine]:::ai
    Disease[Disease Detection Module]:::ai
    Pest[Pest Detection Module]:::ai
    Yield[Yield Estimation Module]:::ai

    Drone -. I1 .-> WebApp
    Sensors -. I2 .-> WebApp
    WebApp -- I3 --> Frost
    WebApp -- I4 --> Disease
    WebApp -- I5 --> Pest
    WebApp -- I6 --> Yield

    classDef external fill:#f3f4f6,stroke:#6b7280,stroke-width:2px,stroke-dasharray: 5 5;
    classDef internal fill:#bfdbfe,stroke:#2563eb,stroke-width:2px;
    classDef ai fill:#bbf7d0,stroke:#16a34a,stroke-width:2px;

    Pest ~~~ Legend
```

### D1 & D2: Detailed Design Diagrams

*(Full D1 Yield/Disease ER diagrams and pipelines are maintained in [D1_Detailed_Design.md](Design_Diagrams/D1_Detailed_Design.md); full D2 edge-case tables and rationale are maintained in [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md).)*

#### D2 Frost Prediction Engine — Data Model (ER Diagram)

**Project Title:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Goal Statement:** Help crop farmers make timely, informed decisions by combining stationary sensor readings and drone imagery to assess frost, disease, and pest risks, estimate crop yield, and provide organized records for planning and research.

```mermaid
erDiagram
    ZONE_CONFIG ||--o{ SENSOR_READING : "defines thresholds for"
    SENSOR_READING ||--|{ FROST_ALERT : "triggers"

    ZONE_CONFIG {
        string zone_id PK
        string growth_stage "e.g., dormant, swollen bud, bud break"
        float critical_temp "adjusted by farmer"
        int min_exposure_duration "default 30 min"
        string expected_cloudiness "weather-service input"
    }
    SENSOR_READING {
        string sensor_id PK
        timestamp tstamp PK
        float air_temp_f "at bud/shoot zone"
        float relative_humidity
        float wind_speed_mph
        string leaf_wetness "wet or dry"
        float soil_temp
        string soil_moisture "dry, normal, moist, saturated"
    }
    FROST_ALERT {
        string alert_id PK
        string zone_id FK
        timestamp issued_at
        int alert_level "1 to 6"
        string frost_type "radiation, advective, mixed"
        string injury_likelihood "low, medium, high"
    }
```

#### D2 Frost Prediction Engine — Behavior & Error Paths (State Machine)

**Project Title:** OMID AI-Based Farm Disease, Pest, Yield, and Frost Detection System  
**Goal Statement:** Help crop farmers make timely, informed decisions by combining stationary sensor readings and drone imagery to assess frost, disease, and pest risks, estimate crop yield, and provide organized records for planning and research.

```mermaid
stateDiagram-v2
    direction TB

    state "Active Monitoring & Rule Processing" as Monitoring {
        Level1_Normal --> Level2_FrostWatch : [Bud swell + rapid cool]
        Level1_Normal --> Level3_FrostWarning : [Sensitive tissue + freeze pattern]
        Level2_FrostWatch --> Level3_FrostWarning : [Conditions worsen]
        Level3_FrostWarning --> Level4_FrostImminent : [Air <= 33°F + cooling / Bud <= 32°F]
        Level4_FrostImminent --> Level5_EventInProgress : [Bud <= critical temp for duration]
        Level5_EventInProgress --> Level6_AllClear : [Temp >= critical+2°F & stable 30m]
    }

    [*] --> Monitoring
    Level6_AllClear --> [*]

    state "Invalid Data Handler" as Data_Error
    state "Degraded Alert State (Retain Current)" as Sensor_Timeout

    Monitoring --> Data_Error : [Invalid RH/Temp OR Spread < -0.2°F]
    Data_Error --> [*] : [Reject reading, await next cycle]

    Monitoring --> Sensor_Timeout : [Sensor misses 1-2 intervals or fails]
    Sensor_Timeout --> Monitoring : [Sensor data restored]
```

### Diagram Conventions (D0, D1, and D2)
| Diagram Type | Figure or Line | Meaning |
| :--- | :--- | :--- |
| **Block Diagram (D0)** | Gray dashed box | External hardware supplied by ECE/ME teams (drone/camera, stationary sensors). |
| **Block Diagram (D0)** | Blue solid box | Web App & API Gateway (user interface, auth, routing, and integration). |
| **Block Diagram (D0)** | Green solid box | Internal AI or rule-processing modules (Frost, Disease, Pest, Yield). |
| **Block Diagram (D0)** | Dashed arrows (`I1`, `I2`) | External hardware data feeds into the Web App & API Gateway. |
| **Block Diagram (D0)** | Solid arrows (`I3`–`I6`) | Internal module request/response interfaces. |
| **Data-Flow Diagram (D0)** | Gray rounded / Blue rect / Yellow cyl | External sources, internal processing stages, and persistent historical/config storage. |
| **ER Diagrams (D1/D2)** | Box / `PK`, `FK`, `UK` | Persistent entity and its primary, foreign, or unique keys. |
| **ER Diagrams (D1/D2)** | Solid / Dashed crow's foot | Identifying vs. non-identifying relationship with cardinality (`\|\|`, `o\|`, `\|{`, `o{`). |
| **State Machine (D2)** | `[*]` / Rounded Box | Initial/terminal state vs. operational alert level or error-handling state. |
| **State Machine (D2)** | Outer Container Box / `[ ]` | Composite state for shared error routing; brackets enclose transition conditions. |

### Component Purpose Summary
| Component | Purpose | Interfaces | Primary Owner |
| :--- | :--- | :--- | :--- |
| **Web App & API Gateway** | Central hub for ingesting drone/sensor data, authenticating users via Firebase JWT, visualizing maps/alerts, and routing internal VPC requests. | In: `I1`, `I2`<br>Out: `I3`–`I6` | Andrea Dall'Ara |
| **Frost Prediction Engine** | Evaluates 6-level frost state machine, Magnus dew point, cooling rates, and radiation vs. advective freeze classification. | `I3` | Cyrus Speicher |
| **Disease Detection Module** | Runs Vision Transformer (ViT) leaf classification and 64x64 multispectral tile screening fused with sensor risk factors. | `I4` | Bridget Trout |
| **Pest Detection Module** | Performs bounding-box object detection on high-resolution RGB imagery for vineyard pests (e.g., spotted lanternfly, Japanese beetle). | `I5` | Bridget Trout |
| **Yield Estimation Module** | Executes YOLO11-SAHI tiled bunch detection, Otsu depth row filtering, and validation-tuned yield estimation. | `I6` | Dang Luu |
| **Glue Components** | Provides cross-cutting Firebase Authentication, SendGrid/Twilio Notifications (15-min batching), Firestore Configuration, and GCP Cloud Logging. | Internal | Andrea Dall'Ara |

### Requirements Traceability Matrix
Every requirement ID maps to a specific design element in D1/D2 and at least one test case in the Test Plan (`Planning/Test_Plan.md`), with no orphan requirements or unmapped test cases.

| Req ID | Requirement Summary | Priority | Design Element (D1/D2) | Test Case ID(s) |
| :--- | :--- | :--- | :--- | :--- |
| **US-03** | Enforce login and role-based access control | High | API Gateway (`ROLE_MAPPING`), Firebase Auth JWT middleware | `TC-01`, `TC-02` |
| **US-05** | Retain long-term records for research export | Med | BigQuery historical DB, `/getHistoricalSeries` aggregator | `TC-19`, `TC-20` |
| **AC-01.2** | Prevent stale sensor data display | High | `SENSOR_READING.tstamp`, `StaleDataMonitor`, Dashboard UI | `TC-03`, `TC-04` |
| **AC-02.1** | Display capture date and field ID | High | `CAPTURE` entity (D1), `group_key` propagation | `TC-11`, `TC-12` |
| **AC-02.2** | Handle empty capture input gracefully | Med | Yield Module `aggregate` empty check (`EC-10`) | `TC-13` |
| **AC-04.1** | Accurate grape bunch counts | High | YOLO11-SAHI tiling, validation-split MAE threshold tuning | `TC-15`, `TC-16` |
| **AC-04.2** | Null yield handling | Med | `YIELD_ESTIMATE.estimated_yield_kg` nullable field, UI fallback | `TC-17` |
| **SEC-1** | Secure internal module communication | High | Internal VPC isolation, API Gateway HTTPS router | `TC-02`, `TC-18` |
| **R-F1** | Distinguish radiation vs. advective frost | High | `FROST_ALERT.frost_type`, Rules 3A and 3C | `TC-05`, `TC-06` |
| **R-F2** | Calculate dew point accurately | High | `DewPointCalculator` (Magnus approximation in Celsius) | `TC-07` |
| **R-F3** | Prevent false all-clear alerts | High | Frost State Machine `Level6_AllClear` 30-min stability rule | `TC-08` |
| **R-F4** | Localized bud/shoot sensor targeting | Med | `SENSOR_READING.air_temp_f` bud-zone evaluation | `TC-09` |
| **R-F5** | Retain zone configuration history | Med | `ZONE_CONFIG` timestamped historic logs | `TC-10` |
| **R-D1** | Screen multispectral tiles and fuse sensor risk | High | Disease Module ViT + 64x64 vine tile classifier (`I4`) | `TC-14` |

## 4. Project Tasks and Timeline

The implementation plan breaks the system into **20 verb-first tasks (T1–T20)** distributed evenly across the four team members (5 tasks each), totaling **794 PERT-estimated hours** across Fall 2026 and Spring 2027:

* **Andrea Dall'Ara (201 hrs / 25.3%):** T1–T5 (API Gateway auth, sensor ingest `I2`, async 202 drone upload queue `I1`, Twilio/SendGrid notifications, interactive map UI).
* **Cyrus Speicher (199 hrs / 25.1%):** T6–T10 (6-level frost FSM, staleness-sweep cloud function, Magnus dew-point math, event-replay test suite, rule vs. AI frost validation).
* **Bridget Trout (196 hrs / 24.7%):** T11–T15 (Disease dataset curation, ViT leaf classifier, pest GSD resolution study, pest bounding-box pipeline, sensor-image fusion).
* **Dang Luu (198 hrs / 24.9%):** T16–T20 (Ground-truth bunch counts, SAHI tiling/merging, monocular depth Otsu row filter, val-split MAE tuning, harvest weight validation).

### Key Spring 2027 Milestones
* **M1 (Jan 29, 2027):** Core sensor ingestion (`I2`) and 6-level Frost Engine live.
* **M2 (Feb 19, 2027):** Vision Pipelines Alpha (ViT disease + YOLO11-SAHI bunch counting).
* **M3 (Apr 02, 2027):** Cincinnati vineyard field validation sign-off.
* **M4 (Apr 20, 2027):** Senior Design Expo demonstration and client hand-off.

### Full Planning Documents
* [Task List (T1–T20)](Tasklist.md)
* [Project Plan, Milestones, Timeline, Effort Matrix, WBS, and Risk Register](Planning/Plan.md)

## 5. ABET Concerns Essay

Our engineering design addresses economic, environmental, ethical, security, and legal constraints:

* **Economic & Accessibility:** Designed for smallholder affordability under a $2,000 interdisciplinary grant with $0 recurring cloud GPU costs, targeting local 6 GB VRAM GPUs and Google Colab.
* **Security & Privacy:** Enforces Firebase JWT role-based access control, internal VPC isolation (`SEC-1`), and strict cross-tenant BigQuery partitioning so individual farms cannot access another grower's proprietary yield or disease data.
* **Safety & Reliability:** Mitigates false all-clear frost alerts via sustained recovery rules and degraded sensor states to prevent catastrophic crop loss.
* **Intellectual Property & Responsible AI:** Tracks all open-source dependencies with SPDX licenses and documents AI model limitations (e.g., low-confidence manual review flags and pest GSD altitude limits).

### Full Ethics & Constraints Documents
* [Ethics and Responsible-Use Statement](Ethics_Statement.md)
* [Design Constraints Essay](constraints_essay.md)
* [Third-Party Attribution (NOTICE)](NOTICE.md)

## 6. PPT Slideshow

The Fall Design Presentation covers our project purpose, team, abstract, simplified D0 architecture, constraints, Fall progress, end-of-term roadmap, division of work, and Spring Expo live/fallback demo plan, revised based on advisor feedback.

### Presentation Artifacts
* [Final Presentation Deck (PDF/PPTX)](Presentation/OMID_CSDESIGN_Presentation.pdf)
* [Documented Advisor Feedback](Presentation/advisor_feedback.md)
* [Recorded Presentation Video](https://drive.google.com/file/d/17gc66VPmtOWemvkOblHM8SB5r8tH6xKm/view)

## 7. Self-Assessment Essays

*(Section 7 is currently in progress and will be populated upon completion of individual self-assessment essays.)*

## 8. Professional Biographies

* **Andrea Dall'Ara:** (Biographies/DallAra_Bio.md)
* **Bridget Trout:** (Biographies/Trout_Bio.md)
* **Dang (Billy) Luu:** (Biographies/Luu_Bio.md)
* **Cyrus Speicher:** (Biographies/Speicher_Bio.md)

## 9. Budget

### Expenses to Date
* **CS Team Direct Expenses:** **$0.00**. All Fall 2026 software design, prototyping, model training, and documentation have been completed using free-tier cloud services, open-source frameworks, and personal/university compute resources.

### Project Grant & Donated / Supplied Items
| Item / Resource | Source / Donor | Estimated Value | Notes |
| :--- | :--- | :--- | :--- |
| **Interdisciplinary Project Grant** | OMID USA (Sponsor) | $2,000.00 | Shared across CS, ECE, and ME capstone teams for hardware and field deployment. |
| **Multispectral/RGB Drone Platform** | ECE/ME Partner Teams / OMID USA | Supplied (Hardware Team) | Provides `I1` imagery feeds; no direct cost to CS software budget. |
| **Stationary Field Sensor Boxes** | ECE Partner Team | Supplied (Hardware Team) | Provides `I2` environmental telemetry; no direct cost to CS software budget. |
| **Cloud & ML Compute** | Google Cloud Free Tier / Google Colab | $0.00 | Used for Firebase Auth/Firestore, BigQuery prototyping, and model training. |

## 10. Appendix

### Repository Links
* **Deliverables Repository:** [https://github.com/OMID-Capstone-AI-Drone/deliverables](https://github.com/OMID-Capstone-AI-Drone/deliverables)

### Key References
* Third-party software licenses and dataset attributions: See [NOTICE.md](NOTICE.md).

### Meeting Notes
* Weekly team syncs and advisor review sessions are logged in [Meeting_Notes/](https://github.com/OMID-Capstone-AI-Drone/deliverables/tree/main/Meeting_Notes)
* Team availability schedule: [team_availability.png](team_availability.png).

### Evidence of 45 Hours of Effort per Member
Each team member maintained an individual design notebook documenting at least 45 hours of design, research, prototyping, and documentation effort during Fall 2026:

| Team Member | Logged Hours | Individual Design Notebook |
| :--- | :--- | :--- |
| **Andrea Dall'Ara** | 45+ hrs | [DallAra_Notebook.md](Notebooks/DallAra_Notebook.md) |
| **Bridget Trout** | 45+ hrs | [Trout_Notebook.md](Notebooks/Trout_Notebook.md) |
| **Dang (Billy) Luu** | 45+ hrs | [Luu_Notebook.md](Notebooks/Luu_Notebook.md) |
| **Cyrus Speicher** | 45+ hrs | [Speicher_Notebook.md](Notebooks/Speicher_Notebook.md) |
