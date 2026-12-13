<div align="center">
  <img src="assets/img/tervia-mascot.svg" alt="Tervia mascot" width="120" />

  <h1>Tervia</h1>

  <p><strong>Ujian terjaga, celah terarah.</strong></p>
  <p>A browser-based monitoring layer for online examinations.</p>

  <p>HTML · CSS · JavaScript · Node.js · WebRTC</p>
</div>

## Overview

Tervia is a multi-role web prototype designed to complement existing Learning Management Systems (LMS) and Computer-Based Testing (CBT) platforms. Instead of replacing the examination platform, Tervia helps administrators prepare sessions, participants complete device checks, and proctors monitor activity and review incidents.

The prototype keeps examination delivery separate from monitoring and leaves decisions about violations to human reviewers.

## Key features

| Feature | Description |
| --- | --- |
| Exam administration | Manage exams, sessions, participants, proctors, external exam links, and assignments. |
| Participant preparation | Confirm identity, check camera and microphone status, and request full-screen sharing before opening the external exam. |
| Live monitoring | View camera and screen streams for the supported live demo participant using WebRTC. |
| Activity timeline | Track device status, connection changes, and other monitoring events. |
| Smart Incident Triage | Group related real monitoring indications within a two-minute window to provide context for review. |
| Human Review | Allow proctors to mark indications as safe or record a violation, with review history and recap. |

## How it works

1. **Admin** creates an exam session, configures the external exam URL, and assigns participants and proctors.
2. **Participant** signs in, confirms identity, checks devices, and shares the entire screen. When the session is active, the participant opens the external exam platform in a new tab.
3. **Proctor** monitors assigned sessions, views participant activity, and reviews indications. Final decisions remain with the proctor.

The external CBT demo is included for demonstration purposes; Tervia itself is not an examination delivery platform.

## Architecture

```mermaid
flowchart LR
    A[Admin browser] --> L[Local prototype data]
    P[Participant browser] --> C[External CBT / LMS]
    P --> S[Node.js signaling and event relay]
    S --> R[Proctor browser]
    P -->|WebRTC camera and screen| R
    R --> H[Incident triage and human review]
```

- **Frontend:** HTML, CSS, and vanilla JavaScript.
- **Server:** Node.js for static serving, signaling, presence, and monitoring event relay.
- **Media:** WebRTC with STUN; no TURN infrastructure is implemented.
- **Storage:** Browser localStorage for prototype data and in-memory server state for live signaling and relayed events. No persistent server database is used.

## Getting started

**Prerequisite:** Node.js and Git.

```bash
git clone https://github.com/dianberlianhutasoit/Tervia.git
cd Tervia
npm start
```

Open [http://localhost:8000](http://localhost:8000). Camera, microphone, and screen-sharing access require browser permission and a secure context (localhost or HTTPS).

### Demo accounts

These are seeded prototype accounts, not production credentials.

| Role | User ID | Email | Demo password |
| --- | --- | --- | --- |
| Admin | `ADM-001` | `admin@tervia.demo` | `demo123` |
| Proctor | `PGW-001` | `pengawas@tervia.demo` | `demo123` |
| Participant | `PST-001` | — | — |

Start by entering the user ID. Staff authenticate using email and password; participants confirm their identity. Adjust the demo session schedule through the admin portal if needed, since entry is restricted to the configured session time in WIB.

### Live demo and simulated data

- **PST-001 / Station A-01:** supports live camera and screen streams while the session and demo signaling server are active. The proctor opens the stream from the selected participant detail.
- **PST-003 and other simulated stations:** demonstration data is explicitly labeled. Simulated face-related indications do not come from camera analysis or AI.
- When a session ends, media tracks stop and the participant is directed to the completion page. Early exit requires confirmation.

## Project structure

```text
Tervia/
├── assets/
│   ├── css/          # Shared styling
│   ├── fonts/        # Local fonts
│   ├── img/          # Brand and image assets
│   └── js/           # Stores, authentication and monitoring logic
├── pages/
│   ├── admin/       # Administration
│   ├── login/       # Role-based entry
│   ├── participant/ # Participant session flow
│   ├── proctor/     # Monitoring and review
│   └── student/     # Legacy participant routes and CBT demo
├── server.js         # Demo server and event relay
└── package.json
```

## Privacy and prototype limitations

Tervia is a functional prototype, not a production-ready secure examination browser.

- Camera and screen media are streamed without server-side recording. Microphone status is checked, but audio is neither transmitted nor analyzed.
- Full-screen sharing is accepted when the browser reports `displaySurface: "monitor"`. This does not prove the number of physical monitors or lock the operating system.
- Browser focus and visibility changes are informational. Camera or screen sharing interruption and connection loss can create indications for human review.
- Incident grouping is not a cheating score or proof of misconduct. There is no automatic cheating determination or punishment.
- Tervia does not read browser history or other tab URLs, block other browsers, or implement OS lockdown.
- Master data and assignments are local to each browser/origin. Relayed monitoring events are held in server memory and disappear on restart.
- The live media implementation is limited to the supported demo participant; other stations use labeled simulated previews.

## Future development

Potential next steps include persistent institutional data storage, stronger authentication and authorization, scalable real-time infrastructure including TURN, institutional LMS/CBT integration, and evaluation of secure exam browser integration. These are development directions, not implemented features.

---

Developed as a Smart Education hackathon prototype for IT COMP 2026.
