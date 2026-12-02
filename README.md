# LoomLens

**Hybrid edge-cloud fabric defect inspection and agentic quality intelligence**

Team **Knurdz (Group 04)** Â· BSc (Hons) in Artificial Intelligence Â· Department of Computational Mathematics, Faculty of Information Technology, University of Moratuwa Â· Industry partner **Zone24x7**

Course: **In24-S3-CM2900** â€” Industry Based AI Software Project Â· 24-week cycle Â· SRS v1.0 dated 30 November 2026

This README is drafted for a new repository in the GitHub organisation [`knurdz-loomlens`](https://github.com/orgs/knurdz-loomlens/). It uses only facts from the team's current documents (see [Resources](#resources)). Nothing has been created on GitHub yet.

---

## Overview

LoomLens is a detection-first, hybrid edge-cloud platform for industrial textile and apparel manufacturing. A commodity edge CPU next to the loom runs classical signal processing on every camera frame, drops the large majority of defect-free frames, and alerts the floor immediately. Compact region-of-interest (ROI) crops are then sent to a cloud plane of AI agents that classify the defect, explain the decision, discover previously unseen defect types, grade the roll, export a cutting-room nest map, and attribute repeating defects to loom rollers.

Roll length and defect positions are tracked in software (optical flow fused with weave-pitch counting), without shaft encoders, and shown as a 2D Virtual Roll Twin. All alerts are advisory decision support: LoomLens must not trigger unconfirmed electro-mechanical loom shutdown.

## Problem

The Interim Report (Â§1.2), following the SRS and the industry partner technical specification, states five problems:

1. **Hardware-dependent automated inspection.** Commercial systems typically rely on dedicated hardware such as rotary shaft encoders, custom LED sensor bars and edge GPU boxes, which limits deployment across many looms. LoomLens constrains edge processing to standard multi-core CPUs without edge GPUs and excludes custom hardware add-ons.
2. **Encoder-based roll tracking.** Without accurate length and position, defects cannot be mapped for grading or cutting-room planning. LoomLens must estimate roll movement from video.
3. **Closed-set classification and novel defects.** Compared commercial systems do not advertise open-set discovery of defect types absent from training data.
4. **Opaque and uncalibrated AI decisions.** Operators need calibrated confidence, visual explanations, and deferral of low-confidence predictions to human review.
5. **Disconnected grading, cutting and maintenance.** Detection alone does not produce a roll grade, a cutting plan, or a maintenance action. LoomLens links detections to ASTM D5430 4-point grading, cutting-room nest maps, and identification of faulty loom rollers from periodic defects.

## Solution

Detection happens first on the edge; cloud enrichment is asynchronous. The six system features (SRS Â§3 / Interim Â§1.5) are:

| Feature | What it does |
| --- | --- |
| **F1. Edge DSP triage and instant alerting** | 2D-FFT notch filtering, Gabor kernels and Sobel variance on a commodity CPU. Target: p95 latency of 5.0 ms per frame, drop 90â€“95% of defect-free frames, floor alert within 50 ms. A LinUCB contextual bandit retunes filters when the weave changes. |
| **F2. Software roll odometry and Virtual Roll Twin** | Farneback optical flow fused with 2D-FFT weft-thread counting maps every defect to metric (x, y) on a 2D Virtual Roll Twin, with no shaft encoder. |
| **F3. Supervised classification and XAI** | ConvNeXt-Tiny with Temperature Scaling classifies six types â€” Hole, Stain, Broken/Missing Yarn, Slub, Weaving Error, Colour Shade Variation â€” and Grad-CAM / LayerCAM produces a heatmap. Confidence below 0.75, or a novel OOD flag, goes to Stage 1 human review. Target: Macro F1 â‰¥ 0.90, ECE < 5%. |
| **F4. Open-set discovery and two-stage HITL** | DINOv2 + PatchCore (memory bank of defect-free fabric **and** known defect classes) flags novel anomalies. Grounded SAM 2 proposes masks; a Floor Inspector confirms in Stage 1 and a QA Supervisor or ML Admin approves in Stage 2. ControlNet may augment rare classes for **training only**. Targets: â‰¥ 85% detection of unknown anomalies, mask IoU > 0.70. |
| **F5. ASTM D5430 grading and nest maps** | 1â€“4 penalty points per defect by length, capped at 4 points per linear yard; points per 100 square yards; First or Second Quality; SVG nest maps and JSON cut plans. |
| **F6. Mechanical diagnostics and forecasting** | After at least three periodic defects, 1D-FFT estimates roller diameter \(D = \lambda / \pi\) (target Â±2.0 mm). A LightGBM / XGBoost agent forecasts the final ASTM score at 25%, 50% and 75% of the run (target MAE < 3.0 points). |

**In scope:** woven and knitted fabrics; the six defect classes above; USB 3.0 or GigE industrial cameras; role-based web dashboards for Floor Quality Inspectors, Garment Cutting Planners, Maintenance Technicians, QA Supervisors and ML/System Administrators.

**Out of scope:** purchase or integration of custom hardware add-ons (encoders, laser selvage trackers, multi-camera GPU edge boxes, top/bottom LED arrays); ERP billing modules; direct loom emergency-stop relays.

## Hybrid edge-cloud architecture

LoomLens is organised into four tiers (Interim Â§1.7, Figure 5.1):

```
Industrial camera
        â”‚  frames
        â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Tier 1 â€” Edge (commodity CPU)      â”‚
â”‚  C++17, OpenCV 4.x, FFTW3, SQLite3  â”‚
â”‚  â€¢ Edge DSP Triage Engine           â”‚
â”‚  â€¢ LinUCB Calibration Agent         â”‚
â”‚  â€¢ Software Odometry Engine         â”‚
â”‚  â€¢ Local floor alert                â”‚
â”‚  â€¢ SQLite ring buffer (offline)     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚ AMQP / TLS
                  â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Tier 2 â€” Message broker            â”‚
â”‚  RabbitMQ 3.12                      â”‚
â”‚  loomlens.events.edge_roi           â”‚
â”‚  loomlens.events.classified         â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚
                  â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Tier 3 â€” Cloud AI agent plane      â”‚
â”‚  Docker / Kubernetes GPU workers    â”‚
â”‚  Python 3.10, PyTorch 2.x, Celery   â”‚
â”‚  â€¢ Classification + Grad-CAM        â”‚
â”‚  â€¢ OOD discovery, SAM 2, HITL,      â”‚
â”‚    ControlNet augmentation          â”‚
â”‚  â€¢ Virtual Roll Twin, ASTM grading, â”‚
â”‚    nest-map export                  â”‚
â”‚  â€¢ 1D-FFT diagnostics + forecast    â”‚
â”‚  PostgreSQL 15 + PostGIS, Redis 7.x â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                  â”‚ REST /api/v1, JWT, HTTPS
                  â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Tier 4 â€” Web dashboards            â”‚
â”‚  React 18, TypeScript, Canvas,      â”‚
â”‚  Tailwind CSS                       â”‚
â”‚  Floor Inspection Console,          â”‚
â”‚  Virtual Roll Twin Map,             â”‚
â”‚  Stage 2 Active Learning UI,        â”‚
â”‚  Mechanical Diagnostic Panel        â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

The edge never waits for the cloud: it alerts the floor as soon as an anomaly is found and publishes a compact ROI crop for asynchronous enrichment.

## Tech stack

From Interim Tables 3.1 and 6.1, and SRS Table 7:

| Layer | Technologies |
| --- | --- |
| Edge processing | C++17, OpenCV 4.x, FFTW3, SQLite3 |
| Cloud AI | Python 3.10, PyTorch 2.x, timm, Celery |
| Models and algorithms | ConvNeXt-Tiny, Grad-CAM / LayerCAM, DINOv2, PatchCore, Grounded SAM 2, ControlNet, LinUCB, DBSCAN, LightGBM / XGBoost |
| Messaging and storage | RabbitMQ 3.12, PostgreSQL 15 + PostGIS, Redis 7.x |
| Frontend | React 18, TypeScript, Canvas API, Tailwind CSS |
| Deployment | Docker, Kubernetes (containerised GPU worker pool); lightweight Linux runtime on the edge |
| Version control | Git, GitHub |
| Design and documentation | Figma, draw.io, PlantUML, Google Docs |

Current exploratory model work uses the [Vision-Model](https://github.com/rkvishwa/Vision-Model) repository (Kumar R.K.K.V.) with sample fabric data on local machine CPUs and webcams. The production codebase structure has **not** been finalised (Interim Â§6.2).

## Team

**Team Knurdz (Group 04)** Â· University of Moratuwa Ã— Zone24x7

| Name | Index | Role |
| --- | --- | --- |
| Kumar R.K.K.V. (Vishva Kumar) | 245520A | Team Leader Â· Module 4: Virtual Roll Twin & Predictive Mechanics |
| Weerasinghe W.Y. | 245545E | Module 1: Edge Signal Processing & Adaptive Triage |
| Prabhath R.G.D.B. | 245532L | Module 2: Cloud Supervised Classification & Explainable AI |
| Peiris M.R.R.A.N. | 245527C | Module 3: Unsupervised Discovery & Active Learning |

Kumar R.K.K.V. is the name used on the SRS, Interim Report and presentation. The Design System documentation is signed â€œPrepared by Vishva Kumarâ€; the same person owns the Vision-Model GitHub account `rkvishwa`. Other first names are not used in the official academic documents, so they are not listed here.

**Supervisors**

- Academic supervisor: Dr. I.T.S. Piyatilake, University of Moratuwa
- Industry supervisor / mentor: Mr. Kanishka Wijayasekara, Solutions Architect, Zone24x7

**Document ownership** (Interim Report Â§8.1 / Team Guide Â§7): literature review â€” Kumar R.K.K.V.; interim report â€” Weerasinghe W.Y.; SRS â€” Prabhath R.G.D.B.; interim presentation â€” Peiris M.R.R.A.N. UI design of the Operator Dashboard is shared by Kumar R.K.K.V. and Peiris M.R.R.A.N.

## Milestones and current progress

Official 24-week schedule: **SRS Table 9**, with status in **Interim Report Table 6.2** (also on the Interim Presentation plan slide). No calendar date for the start of Week 1 was found in the sources, so phases are given as week ranges only.

An earlier proposal and the Architecture & Technical Specification PDF used a different grouping (Weeks 1â€“3, 4â€“6, 7â€“12, 13â€“18, 19â€“24). The SRS / Interim table below is the current plan.

| Phase | Deliverables | Workstream focus | Status (as of the Interim Report, 2 December 2026 documents) |
| --- | --- | --- | --- |
| Weeks 1â€“4 | SRS baseline, data ingestion pipeline, C++ edge prototype | System architecture; edge signal processing (Weerasinghe W.Y.) | **SRS complete**; data ingestion and edge prototype **pending the NDA** (dataset and edge hardware) |
| Weeks 5â€“10 | ConvNeXt baseline, software odometry fusion, Grad-CAM | Supervised AI (Prabhath R.G.D.B.); roll odometry (Kumar R.K.K.V.) | **In progress:** model testing and custom model benchmarking on public fabric data; training on Zone24x7 data pending the NDA |
| Weeks 11â€“16 | DINOv2 OOD, Grounded SAM 2 auto-labelling, two-stage HITL UI | Unsupervised discovery and active learning (Peiris M.R.R.A.N.) | HITL **UI design complete**; model work **pending** the Zone24x7 dataset |
| Weeks 17â€“20 | ASTM D5430 grading engine, 1D-FFT mechanical diagnostics | Virtual Roll Twin and predictive mechanics (Kumar R.K.K.V.) | Roll Twin and diagnostics **UI designs complete**; engine work **not started** |
| Weeks 21â€“24 | System integration testing, Zone24x7 final evaluation demo | All workstreams | **Not started** |

**Completed** (Interim Â§6.1, Â§6.6 and presentation progress slide): SRS v1.0; literature review; UI designs in Figma (LoomLens Design System); 13 analysis and design diagrams.

**In progress:** testing AI models on public fabric images; custom model benchmarking in the Vision-Model repository; interim report and interim presentation; the Zone24x7 NDA process (ongoing). No evaluation results are reported at the interim stage.

**Waiting on the NDA:** Zone24x7 fabric dataset and edge hardware; C++ edge prototype on target hardware; training on Zone24x7 data; DINOv2 / PatchCore and Grounded SAM 2 work.

**Important:** â€œNo part of the production system has been built yet, because the edge hardware and the Zone24x7 dataset will only be provided once the NDA is complete.â€ (Interim Report Â§6.5.) Current testing uses team membersâ€™ local machine CPUs and webcams.

## Proposed repository structure

From Interim Report Â§6.2 (planned organisation; **not yet finalised**):

```
edge/              C++17 edge node: DSP Triage, LinUCB, Software Odometry, SQLite ring buffer
cloud/agents/      Python services for the seven cloud AI agents
cloud/services/    ASTM D5430 grading engine, nest-map exporter, REST API (/api/v1)
contracts/         Shared AMQP topic and REST payload schemas (UTF-8 JSON, UUID v4 event IDs)
frontend/          User-facing dashboards (React 18 / TypeScript)
deploy/            Docker images and Kubernetes configuration
docs/              SRS, reports and diagrams
```

Integration rule from the same section: the edge and cloud communicate only through `loomlens.events.edge_roi` and `loomlens.events.classified`; dashboards communicate with the cloud only through the documented REST endpoints (for example `/api/v1/rolls/{id}/twin`, `/api/v1/rolls/{id}/nestmap`, `/api/v1/hitl/stage1/verify`).

Exploratory model experiments currently live in a separate personal repository: [github.com/rkvishwa/Vision-Model](https://github.com/rkvishwa/Vision-Model).

## Resources

Canonical current documents (prefer these over earlier drafts if wording differs):

- [Software Requirements Specification for LoomLens v1.0](https://docs.google.com/document/d/18-UefRpv0lRdZudtYfUJJmNEef-Cb_Z0Fwg2uYPWy3s/edit) (30 November 2026)
- [Interim Report](https://docs.google.com/document/d/1KsqXxCO9IBuWaWhpPiMnjqwKIjT2ldL8KG1ldW5bYy8/edit)
- [LoomLens: Interim Presentation \| Knurdz (Group 04)](https://docs.google.com/presentation/d/10YbJmOch6Z6apmXbvjko4VDu7-JQitnjBF112qs9ZuU/edit) (newer deck; still in progress â€” title date is â€œ[To add]â€)
- [LoomLens Team Guide: Who Does What](https://docs.google.com/document/d/1vTvo0SS-trMsyLb9wPZeJILqGZ7kFDotLpED3ODgoB0/edit)
- [LoomLens Design System & App UI â€” Documentation (v0.1)](https://docs.google.com/document/d/1KyF3B-eWouSsDClC9a2_vytFT4OQWjOdclPi_YdKQE0/edit) (2 December 2026)
- [LoomLens â€” Design System (Figma)](https://www.figma.com/design/IulkthnH8FIgDZQLGKJyGX/LoomLens---Design-System)
- [Project proposal](https://docs.google.com/document/d/1GYiwkqch8AHdJYxrKnv9RdwOkd14ZMtFr1kvZilON84/edit)
- [LoomLens Project Architecture & Technical Specification (PDF)](https://drive.google.com/file/d/1t2dceG4aXJP9qyLOn7Qk4VSPFKkSOznT/view)
- [SRS Drive folder](https://drive.google.com/drive/folders/1EqHe0u5JhwMK6CXPA5LVnrnLHlZI2hMg?usp=sharing) (contains the earlier â€œGroup 4 - SRS.pdfâ€, 20 November 2026)
- [LoomLens deck assets (Drive folder)](https://drive.google.com/drive/folders/1az6790paRXpZ8MaNLGphlzOoLiTMRP32)
- [Vision-Model repository](https://github.com/rkvishwa/Vision-Model)
- [GitHub organisation knurdz-loomlens](https://github.com/orgs/knurdz-loomlens/)

Earlier SRS drafts and an earlier copy of the interim presentation are listed in `sources.md`.

## Licence and data

Mill fabric images provided by Zone24x7 are governed by a non-disclosure agreement and must not be distributed outside authorised project infrastructure (SRS DATA-1, SEC-3). No licence for this repository has been chosen in the sources reviewed here.
