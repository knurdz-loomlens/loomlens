# GitHub Project setup — LoomLens

Suggested configuration for a GitHub Project (v2) in the organisation [`knurdz-loomlens`](https://github.com/orgs/knurdz-loomlens/). Linked to a new repository (suggested name: `loomlens`) in that org. **Do not treat this file as having created the project; it is a draft only.**

Statuses, milestone ranges and owners come from the Interim Report (especially Table 6.2 and §§6.1–6.6), the Team Guide, SRS Tables 8–9 and 13, and the Interim Presentation progress slides. There is **no calendar date** in those sources for the start of Week 1, so due dates should be left unset until the team confirms the cycle start.

## Name

**LoomLens**

(Alternative if the org already uses that name for something else: **LoomLens 24-week delivery**.)

## Short description

24-week delivery board for LoomLens, a hybrid edge-cloud fabric defect inspection and agentic quality intelligence platform. Team Knurdz (Group 04), University of Moratuwa × Zone24x7. CM2900 Industry Based AI Software Project.

## Project README text

Suggested text to paste into the GitHub Project README:

---

# LoomLens — project board

Team **Knurdz (Group 04)** · University of Moratuwa, Department of Computational Mathematics · Industry partner **Zone24x7**.

This board tracks the 24-week plan in the [SRS v1.0](https://docs.google.com/document/d/18-UefRpv0lRdZudtYfUJJmNEef-Cb_Z0Fwg2uYPWy3s/edit) (Table 9) and the status recorded in the [Interim Report](https://docs.google.com/document/d/1KsqXxCO9IBuWaWhpPiMnjqwKIjT2ldL8KG1ldW5bYy8/edit) (Table 6.2, 2 December 2026 documents).

**How to read status**

- **Done** — explicitly complete in those sources (SRS, literature review, Figma UI designs, design diagrams, proposal, architecture specification, team guide, design-system documentation).
- **In Progress** — explicitly ongoing (interim report, interim presentation, Zone24x7 NDA, public-data model testing, Vision-Model custom-model benchmarking).
- **Todo** — pending, not started, or planned for a later week. Several implementation issues are blocked until the NDA unlocks the Zone24x7 dataset and edge hardware.
- Issues whose status was inferred (because a source did not name it directly) are marked `status_inferred: true` in `tasks.json`.

**Current snapshot (from the Interim Report)**

- UI designs are complete in Figma ([LoomLens Design System](https://www.figma.com/design/IulkthnH8FIgDZQLGKJyGX/LoomLens---Design-System)).
- The literature review and SRS are complete.
- The interim report and interim presentation are in progress.
- The NDA process with Zone24x7 is ongoing. No part of the production system has been built yet.
- Exploratory model work: [github.com/rkvishwa/Vision-Model](https://github.com/rkvishwa/Vision-Model).

**Workstreams**

| Module | Lead | Focus |
| --- | --- | --- |
| 1. Edge Signal Processing & Adaptive Triage | Weerasinghe W.Y. | DSP triage, LinUCB, SQLite buffer, Floor Inspection Console |
| 2. Cloud Supervised Classification & XAI | Prabhath R.G.D.B. | ConvNeXt-Tiny, Temperature Scaling, Grad-CAM, SRS |
| 3. Unsupervised Discovery & Active Learning | Peiris M.R.R.A.N. | DINOv2 + PatchCore, Grounded SAM 2, HITL, ControlNet, interim presentation |
| 4. Virtual Roll Twin & Predictive Mechanics | Kumar R.K.K.V. (Team Leader) | Odometry, Roll Twin, ASTM D5430, nest maps, 1D-FFT diagnostics, forecasting |

RabbitMQ, PostgreSQL, React dashboards and Docker/Kubernetes are shared. Agree contract changes before changing `loomlens.events.*` or `/api/v1` schemas.

**Source of truth for requirements:** the SRS, not this board. Close or add issues when Table 13 (open issues) or the acceptance checklist changes.

---

## Custom fields

GitHub Project v2 fields:

### Status (built-in or single-select)

Use the three statuses the team asked to file against, matching Table 6.2 wording:

| Option | Colour | Meaning |
| --- | --- | --- |
| Todo | Gray (`#B0B0B0`) | Not started, planned, or pending a dependency |
| In Progress | Yellow (`#E4B31A`) | Actively under way in the sources |
| Done | Green (`#2DA44E`) | Explicitly complete |

Optional extra option (not required, useful once the board is live):

| Option | Colour | Meaning |
| --- | --- | --- |
| Blocked (NDA) | Orange (`#D18616`) | Waiting on the Zone24x7 NDA, dataset, or edge hardware |

If the extra option is not created, keep blocked work in **Todo** and apply the `blocked-nda` label.

### Priority (single-select)

| Option | Colour | Source |
| --- | --- | --- |
| High | Red (`#B60205`) | SRS Table 13 High, or a Weeks 1–4 / blocking / acceptance-critical item (those latter cases are flagged `priority_inferred` in `tasks.json`) |
| Medium | Yellow (`#E4B31A`) | SRS Table 13 Medium, or inferred medium |
| Low | Gray (`#B0B0B0`) | SRS Table 13 Low, or inferred low |

### Component (single-select)

| Option | Maps to labels |
| --- | --- |
| Edge | `edge` |
| Cloud AI | `cloud`, `ml` |
| Frontend | `frontend` |
| Hardware | `hardware` |
| Docs | `docs` |
| Research / evaluation | `research` |
| Shared infrastructure | contracts, database, security, deploy (often several labels) |

### Milestone / Iteration (single-select)

Align with SRS Table 9 / Interim Table 6.2. Do not invent calendar dates.

| Option | Contents |
| --- | --- |
| Weeks 1–4 | SRS, data ingestion, C++ edge prototype, NDA, contracts, diagrams, most documentation |
| Weeks 5–10 | ConvNeXt baseline, Grad-CAM, software odometry fusion, related ISS-02 / ISS-03 / ISS-06 |
| Weeks 11–16 | DINOv2 / PatchCore, Grounded SAM 2, two-stage HITL, ControlNet, ISS-04, ISS-07 |
| Weeks 17–20 | ASTM grading, nest maps, 1D-FFT diagnostics, forecast agent, ISS-05, ISS-08 |
| Weeks 21–24 | Integration testing, security hardening, React implementation wrap-up, Zone24x7 final demo |
| Cross-cutting | Only if an item truly spans phases; prefer a single phase from the tables |

### Start date and Target date (date fields)

Leave empty until the team sets the Week 1 calendar start. SRS Table 13 target weeks (Week 4, 6, 8, 10, 12, 16, 18, 20) are recorded as `target_week` on the corresponding tasks in `tasks.json` and should be converted to dates only after the cycle start is known.

### Assignee

Use GitHub usernames once members are added to the org. The only handle confirmed in the sources is **`rkvishwa`** (Kumar R.K.K.V.). Do not invent handles for Weerasinghe W.Y., Prabhath R.G.D.B., or Peiris M.R.R.A.N.

## Views

### 1. Board by status (default Kanban)

- Group by **Status** (Todo · In Progress · Done), optional **Blocked (NDA)** column if that field value exists.
- Card shown fields: title, Priority, Component, Milestone / Iteration, assignees, labels.
- Filter: current iteration optional later; start with all open items plus recently completed documentation so the “Done” column reflects interim progress.

### 2. Table

Spreadsheet of every item, sortable, with columns:

- Title, Status, Priority, Component, Milestone / Iteration, Assignees, Labels, `target_week` (or Target date), Linked pull requests.

Useful for the weekly team meeting and for checking Table 6.2 coverage.

### 3. Roadmap

Timeline grouped by **Milestone / Iteration** (Weeks 1–4 through 21–24). Will look sparse until start/target dates are filled. Until then, use this view as a phase swimlane rather than a dated Gantt.

### Additional views (optional)

- **By workstream / component** — board or table grouped by Component (or by assignee) so each module lead sees their slice.
- **Open issues (SRS Table 13)** — table filtered to labels `iss` or titles starting `ISS-0`.
- **Blocked on NDA** — table or board filtered to `blocked-nda`.

## Labels (repository)

Create these on the repo and use them on issues that the Project will ingest.

| Label | Colour | Use |
| --- | --- | --- |
| `edge` | `#1D76DB` | Edge node, DSP, LinUCB, SQLite buffer, odometry (edge-side) |
| `cloud` | `#5319E7` | Cloud services, APIs, broker, storage, deploy |
| `ml` | `#B60205` | Models, training, agents, evaluation metrics |
| `hardware` | `#E4E669` | Edge CPU, cameras, NDA hardware access |
| `docs` | `#0075CA` | SRS, reports, presentations, guides, specifications |
| `research` | `#C5DEF5` | Literature, benchmarking, evaluation campaigns |
| `frontend` | `#D4C5F9` | Figma, design system, React dashboards |
| `blocked-nda` | `#D93F0B` | Cannot proceed until the Zone24x7 NDA, dataset, or hardware is available |
| `iss` | `#FBCA04` | Item from SRS Table 13 (ISS-01 to ISS-08) |

## GitHub milestones (repository)

Create one milestone per phase. **Due dates: unset** until Week 1’s calendar start is known. Descriptions below are copied from SRS Table 9 / Interim Table 6.2.

| Milestone | Description |
| --- | --- |
| Weeks 1–4 | SRS baseline, data ingestion pipeline, C++ edge prototype. Workstream: system architecture and edge signal processing (Weerasinghe W.Y.). Current status: SRS complete; data ingestion and edge prototype pending the NDA. |
| Weeks 5–10 | ConvNeXt baseline, software odometry fusion, Grad-CAM. Workstream: supervised AI (Prabhath R.G.D.B.) and roll odometry (Kumar R.K.K.V.). Current status: in progress on public fabric data; Zone24x7 training pending the NDA. |
| Weeks 11–16 | DINOv2 OOD, Grounded SAM 2 auto-labelling, two-stage HITL UI. Workstream: unsupervised discovery and active learning (Peiris M.R.R.A.N.). Current status: HITL UI design complete; model work pending the dataset. |
| Weeks 17–20 | ASTM D5430 grading engine, 1D-FFT mechanical diagnostics. Workstream: Virtual Roll Twin and predictive mechanics (Kumar R.K.K.V.). Current status: UI designs complete; engine work not started. |
| Weeks 21–24 | System integration testing, Zone24x7 final evaluation demo. All workstreams. Current status: not started. |

## How to load tasks

1. Create the repository and this Project in `knurdz-loomlens`.
2. Create the labels and milestones above.
3. Create one GitHub Issue per object in `tasks.json` (title, markdown body, labels, milestone). Put academic names in the issue body until GitHub handles are known; assign `rkvishwa` only on Kumar R.K.K.V. items, and only if he wants that.
4. Add those issues to the Project and set Status / Priority / Component / Iteration to match each JSON record.
5. Do not close Done items until the issues actually exist and the team is happy they reflect the documents.

`tasks.json` counts at draft time: see the `counts` object in that file.

## Conflicts and rules of precedence

If documents disagree, prefer **SRS v1.0 and the Interim Report** over the earlier proposal and the Architecture & Technical Specification PDF. Known differences:

- Week grouping differs (see README).
- The earlier documents assign the Synthetic Augmentation Agent to Member 1; the SRS, Interim Report and Team Guide assign it to Peiris M.R.R.A.N.
- The Interim Presentation states “> 28 pts: Second Quality” while SRS Table 13 still lists ISS-07 (define the exact Second Quality threshold) as open. Keep ISS-07 open until the team confirms the official figure.
