# AquaLedger — Drinking Water Quality Management System

## Team members

| Student ID | Name | Project role | Email |
| --- | --- | --- | --- |
| 00724105101024 | Sakif Ahmed Rafi | Back-end | sakif.cse.00724105101024@aust.edu |
| 00724105101012 | Tosin Yeasir | Front-end | tasin.cse.00724105101012@aust.edu |
| 00724105101017 | M. Hossain Ibna Ehsan | Lead | ehsan.cse.00724105101017@aust.edu |

## Project overview

### Objective

AquaLedger is a proposed web-based management system for drinking-water suppliers and water-treatment businesses. It helps a business organize production batch records, water-quality test results, inspections, equipment, maintenance tasks, and maintenance expenses in one workspace.

The goal is to make operational records easier to review and follow up. The system can flag recorded failed quality tests and pending inspections so business owners and staff can see which items need attention.

AquaLedger records test results entered by the business. It does not physically test, filter, or treat water.

### Target audience

- Drinking-water suppliers
- Water-treatment businesses
- Business owners and staff responsible for batches, testing, inspections, or equipment maintenance

### Project type

A small-business productivity and operational-support system. Its purpose is to improve organization and support human review of water-quality and maintenance records.

## Proposed solution

A business creates a record for each production batch, including its code, production date, and volume. Staff associate inspection and water-quality test records with batches, enter measured results, and review the inspection status. Failed results and pending inspections can be flagged for follow-up.

Alongside batch work, the business records its treatment equipment and filters, tracks replacement dates, and manages maintenance tasks and expenses. A centralized dashboard and reports give the owner an overview of operational status.

The physical water-treatment process and the actual tests are performed by the business. AquaLedger stores and organizes the records; it does not control treatment equipment or certify water as safe.

## Core features

1. **Production batch management** — Create and manage batch records with batch code, production date, volume, and status.
2. **Water-quality testing** — Record measured results against configured quality parameters and their ranges. Identify results that fall outside a configured range.
3. **Inspection management** — Schedule inspections, track dates and statuses, and record who performed an inspection. Keep pending inspections visible.
4. **Equipment and maintenance tracking** — Record equipment and filters, installation and replacement dates, maintenance tasks, completion status, and related expenses.
5. **Dashboard and performance reports** — Give business owners a centralized view of batch status, inspection follow-up, quality records, and maintenance activity and expenses.

## User workflow

1. Set up the business profile and configure its quality parameters.
2. Add production equipment and any filters that need replacement tracking.
3. Create a record when the business produces a batch.
4. Schedule an inspection and enter the water-quality results.
5. Review the batch status and follow up on failed results or pending inspections.
6. Track equipment service, filter replacement, and maintenance expenses.
7. Review current activity and summaries from the dashboard and reports.

## Proposed technology stack

| Area | Proposed technology |
| --- | --- |
| Frontend | Next.js with CSS |
| Backend | PHP Laravel |
| Database | PostgreSQL |
| Rendering method | To be decided: server-side rendering (SSR) or client-side rendering (CSR) |

The stack is the proposed project direction; final choices and integration details will be confirmed during implementation.

## Project features and API outline

The following are approximate REST-style operations for planning. Route names and request details may change during implementation.

| Resource | Example operations |
| --- | --- |
| Authentication | `POST /api/login`, `POST /api/logout`, `GET /api/me` |
| Production batches | `GET /api/batches`, `POST /api/batches`, `GET /api/batches/{id}`, `PUT /api/batches/{id}`, `DELETE /api/batches/{id}` |
| Inspections | `GET /api/inspections`, `POST /api/inspections`, `GET /api/inspections/{id}`, `PUT /api/inspections/{id}` |
| Test results | `GET /api/inspections/{id}/results`, `POST /api/inspections/{id}/results`, `PUT /api/test-results/{id}`, `DELETE /api/test-results/{id}` |
| Test schedules | `GET /api/test-schedules`, `POST /api/test-schedules`, `PUT /api/test-schedules/{id}`, `DELETE /api/test-schedules/{id}` |
| Quality parameters | `GET /api/quality-parameters`, `POST /api/quality-parameters`, `PUT /api/quality-parameters/{id}`, `DELETE /api/quality-parameters/{id}` |
| Equipment and filters | `GET /api/equipment`, `POST /api/equipment`, `GET /api/equipment/{id}`, `PUT /api/equipment/{id}`, `DELETE /api/equipment/{id}` |
| Maintenance tasks | `GET /api/maintenance-tasks`, `POST /api/maintenance-tasks`, `PUT /api/maintenance-tasks/{id}`, `DELETE /api/maintenance-tasks/{id}` |
| Dashboard and reports | `GET /api/dashboard`, `GET /api/reports` |

The proposed login flow uses an email address and password. The authentication mechanism (for example, session-based authentication or tokens) is to be decided.

## UI design

The project includes light and dark desktop UI mockups for the main workflows.

- [Open the UI gallery](website_UI/index.html)
- [Browse light-theme mockups](website_UI/light/)
- [Browse dark-theme mockups](website_UI/dark/)

The mockups are design references and include illustrative dates, records, chart values, and quality ranges. They are not live data or validated water-quality guidance. No hosted Figma or other external design link has been provided; the gallery is stored in this repository.

## Proposed milestones

### Milestone 1 — Project foundation and business records

- Confirm project roles, rendering approach, and initial workflow.
- Set up the Next.js frontend, Laravel backend, and PostgreSQL project.
- Create the business profile and user sign-in flow.
- Build production batch and equipment record screens and basic management operations.

### Milestone 2 — Quality testing and inspections

- Add configurable quality parameters and ranges.
- Add inspection scheduling and inspection status tracking.
- Record batch-linked water-quality test results.
- Show failed test results and pending inspections for follow-up.

### Milestone 3 — Maintenance and operational overview

- Add filter replacement and maintenance task records.
- Track maintenance completion and expenses.
- Build the centralized dashboard and performance reports.
- Review the main workflows and prepare the project demonstration.

## Scope notes

- Water is treated and tested by the business using its own process and equipment.
- AquaLedger records batch information and test results; it does not monitor or control the physical water supply.
- Quality ranges are configured by the business and should not be treated as universal standards.
- Dashboard figures in the UI mockups are sample values.
- The proposed scope does not include customer QR-code scanning or public access to quality reports.

