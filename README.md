<div align="center">

# UniReserve

### Smart campus bookings without scheduling collisions

<img src="assets/unireserve-app.png" alt="UniReserve unified campus lab and resource hub" width="100%" />

**A browser-native campus portal for discovering shared resources, preventing booking conflicts, managing approvals, and issuing verifiable digital access passes.**

[Open the app](app/index.html) · [Read the project report](docs/Project_Report.pdf) · [View the synopsis](docs/UniReserve_Synopsis.pdf)

</div>

---

## The idea in one glance

UniReserve replaces paper registers and scattered chat messages with one clear workflow for shared campus labs, maker spaces, seminar rooms, and equipment. Students can discover resources and request time slots. Faculty can approve or reject requests. Laboratory staff can verify a printable access pass. Administrators can export an auditable reservation log.

The project was created as **Minor Project – I (MCA-169)** during the **MCA 1st Semester, Academic Session 2026–27**, at Echelon Institute of Technology.

## Why this project matters

Shared academic facilities are scarce, time-bound resources. When bookings are managed manually, double-bookings, unclear ownership, wasted visits, and weak equipment accountability follow. UniReserve focuses on the operational moment where those problems occur: **before a reservation is confirmed**.

The portal runs a deterministic interval-overlap check against existing bookings. Conflicting requests are blocked immediately, approved requests move through a structured governance queue, and each cleared session produces a printable pass tied to the student’s identity, resource, reference ID, and time window.

## Core workflow

| Step | Experience | Outcome |
|---:|---|---|
| **01** | Browse the searchable campus resource catalogue | Find labs, maker spaces, seminar halls, and hardware kits by category or keyword. |
| **02** | Select a date, start time, duration, and purpose | Apply fair-use rules, including the three-hour continuous-booking limit. |
| **03** | Run the conflict engine | Reject overlapping or invalid requests before they enter the queue. |
| **04** | Review through the Faculty / Admin portal | Approve, reject, delete, register resources, and inspect the schedule. |
| **05** | Generate the digital Campus Access Pass | Give laboratory attendants a simple, printable clearance record. |
| **06** | Export the reservation register | Produce CSV audit logs for departmental review and infrastructure planning. |

## Feature map

### Student portal

Students can browse a live resource catalogue, filter by resource type, search by name or faculty in-charge, submit conflict-checked booking requests, track request status, and print approved digital access passes.

### Faculty portal

Faculty users can review incoming requests, approve or reject reservations, prioritize academic lab bookings, and view the department-approved schedule.

### Administrator portal

Administrators have master-queue visibility, resource inventory management, new facility registration, reservation deletion, role-switching simulation, and CSV audit export.

### Rules that protect shared access

- Reservations cannot be made for past dates.
- Continuous allocation is capped at three hours.
- Overlapping bookings for the same resource and date are blocked deterministically.
- Student, faculty, and administrator views are separated through role-aware workflows.
- Records persist across browser refreshes through HTML5 LocalStorage.

## Architecture

UniReserve is intentionally lightweight and browser-native. Its four cooperating layers are:

1. **Presentation layer** — semantic HTML5, responsive cards, Tailwind CSS, and print styles.
2. **Role-aware controller** — Student, Faculty, and Administrator portal states.
3. **Conflict-resolution engine** — interval validation for resource, date, start time, and duration.
4. **Persistence and reporting** — JSON records in LocalStorage, printable passes, and browser-generated CSV exports.

```text
Student / Faculty / Admin views
            ↓
Role-aware single-page controller
            ↓
Interval-overlap validation + business rules
            ↓
LocalStorage records + access-pass / CSV outputs
```

## Technology choices

| Area | Current prototype | Future-ready extension |
|---|---|---|
| Interface | Semantic HTML5 + Tailwind CSS | Native mobile interfaces |
| Runtime | Vanilla ES6+ JavaScript | Server-side validation service |
| Persistence | HTML5 LocalStorage with JSON records | PostgreSQL or managed cloud database |
| Identity | Simulated Student / Faculty-Admin role switcher | University LDAP / OAuth2 SSO |
| Reporting | Blob API CSV export and print CSS | Utilization analytics dashboards |
| Physical access | Printable Campus Access Pass | RFID turnstiles, smart locks, IoT integration |
| Notifications | Not included in prototype | Email, WhatsApp, or push reminders |

## Interface highlights

### Conflict prevention

![UniReserve workflow and resource catalogue](assets/workflow-and-catalog.png)

The catalogue and request flow keep discovery, availability, and validation in one experience rather than scattering them across registers and messages.

### Governance and accountability

![UniReserve access passes and faculty governance](assets/governance-and-access.png)

The approval queue, printable access pass, and CSV audit trail connect digital authorization with physical laboratory access.

## Quick start

No build tool, package manager, database, or server is required for the current prototype.

```bash
git clone https://github.com/r-DS16/UniReserve-Campus-Portal.git
cd UniReserve-Campus-Portal
# Open app/index.html in any modern browser
```

The app is a self-contained demonstration and uses browser-local state. To reset demo data, use the reset action inside the application rather than editing files manually.

## Scope and honest limitations

This repository contains a functional browser-native prototype rather than a production multi-user service. Role switching is simulated, persistence is device-local, and there is no cloud database, university SSO, push notification service, recurring booking engine, waitlist, or live integration with campus ERP and timetable systems. These are deliberate boundaries documented in the academic report, not hidden assumptions.

## Future roadmap

The natural next release would move validation and persistence to a shared server, add university authentication, introduce live availability across departments, support waitlists and recurring bookings, send reservation reminders, and connect approved reservations to RFID or smart-lock infrastructure. A later analytics layer could expose utilization, peak-demand windows, cancellation patterns, and resource-level planning signals.

## Project team

**Rayan Dutt Sahu** · `26-MCA-003`  
**Vansh Rathore** · `26-MCA-004`  
**Harshita Yadav** · `26-MCA-005`

Academic project completed under the Department of Computer Application, Echelon Institute of Technology, affiliated with Guru Gobind Singh Indraprastha University (GGSIPU), New Delhi.

## Repository contents

```text
├── app/
│   ├── index.html                    # Easy-to-open app entry point
│   └── UniReserve_web_app.html       # Original Drive-delivered web app
├── assets/
│   ├── unireserve-app.png            # README hero capture of the live landing view
│   ├── workflow-and-catalog.png      # Workflow and resource catalogue visuals
│   └── governance-and-access.png     # Conflict, pass, and audit visuals
├── docs/
│   ├── Project_Report.pdf
│   ├── UniReserve_Synopsis.pdf
│   └── UniReserve_Rayan_Topic_Guide.pdf
└── README.md                         # Project landing page
```

## Author

**Rayan Dutt Sahu**  
Aspiring Data Analyst · MCA student · Bachelors in Computer Applications in Data Science

[LinkedIn](https://linkedin.com/in/r-ds-05071216r/) · [GitHub](https://github.com/r-DS16)
