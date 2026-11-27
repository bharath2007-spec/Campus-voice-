# CampusVoice — Student Complaint Management System

> Your Voice Matters. Together, We Make Campus Better.

![Status](https://img.shields.io/badge/Status-Demo-blue) ![Deployment](https://img.shields.io/badge/Deployment-Vercel-black) ![Domain](https://img.shields.io/badge/Domain-Campus%20Management-teal)

## Live Demo

**[Explore CampusVoice](https://campus1voice.vercel.app/)**

## Overview

CampusVoice is a web-based campus grievance management prototype designed to help students report campus-related problems, follow complaint progress and communicate with the relevant departments through a unified interface. It presents dedicated student, staff and administrator access options and demonstrates a transparent complaint resolution workflow.

## Problem Statement

Traditional campus complaint processes can involve manual paperwork, unclear departmental responsibilities, delayed responses and limited visibility into complaint status. CampusVoice proposes a centralized digital solution to simplify reporting, improve accountability and make complaint updates easier to access.

## Objectives

- Provide a convenient platform for reporting campus issues.
- Demonstrate category-based departmental routing and ticket tracking.
- Improve communication between students and campus departments.
- Present complaint statistics and service-level performance through dashboards.
- Reduce reliance on manual complaint handling in a future production implementation.

## Key Features

| Feature | Description |
| --- | --- |
| Demo sign-in | Enter a sample email address or phone number and select a portal. |
| Role selection | Student, Staff and Admin access options. |
| Complaint submission | Guided complaint-reporting interface. |
| Ticket tracking | Track complaints using unique ticket IDs and resolution milestones. |
| Department routing | Demonstrates assignment of issues to relevant campus teams. |
| Student dashboard | Complaint summaries, status breakdown and recent activity. |
| Administration dashboard | Analytics, complaint queues, escalations and department performance views. |
| Communication | Messages, announcements and notification interfaces. |
| Anonymous reporting | Simulated anonymous-reporting option; not a secure privacy mechanism. |
| Theme switching | Light/dark appearance control. |
| Mobile interface | Mobile-oriented navigation and complaint tracking views. |
| Reporting | Administrative CSV export option presented in the interface. |

## Complaint Categories

| Category | Example issues |
| --- | --- |
| Hostel & Facilities | Plumbing, electrical faults and residence maintenance |
| IT & Campus Wi-Fi | Internet connectivity, projectors and lab computers |
| Academic & Grading | Course schedules, exams and academic concerns |
| Campus Safety & Lighting | Lighting and campus transport safety concerns |
| Dining & Nutrition | Hygiene, meal billing and allergen labeling |
| Transport & Parking | Shuttle delays, bicycle parking and permits |

The homepage advertises 12 categories; the six above are explicitly displayed there.

## User Roles

| Role | Intended purpose |
| --- | --- |
| Student | Submit complaints, review tickets, track progress and view updates. |
| Staff | Intended to support departmental complaint handling and progress updates. |
| Admin | Monitor complaint queues, escalations, department performance and analytics. |

Role selection in the current demo is not a security boundary. Staff-specific operations were not independently verified.

## Complaint Resolution Workflow

```mermaid
flowchart TD
    A[Open CampusVoice] --> B[Select portal and enter demo contact]
    B --> C[Submit complaint]
    C --> D[Select complaint category and provide details]
    D --> E[Generate tracking ticket]
    E --> F[Route to relevant department]
    F --> G[Review and process complaint]
    G --> H[Update resolution milestones]
    H --> I[Resolve complaint and collect feedback]
```

This diagram represents the intended workflow showcased by the prototype, not a verified server-side process.

## Getting Started

1. Open the [live demo](https://campus1voice.vercel.app/).
2. Choose **Submit a Complaint** or switch to a portal.
3. Select Student, Staff or Admin.
4. Enter a fictional email address (for example, `student@example.com`) or sample phone number.
5. Continue to explore the selected portal and its available screens.
6. Try the ticket-tracking interface with the sample ticket `CV-2026-0842`.

### Local Development

The source repository and build configuration were not supplied. Clone the project's repository once available and follow its actual build instructions. If the project is a standalone HTML application, open its HTML entry point in a modern browser or serve its folder with a local static web server.

## Technology & Deployment

- **Application type:** Web-based campus complaint management prototype
- **Hosting:** Vercel (public deployment URL)
- **Interface:** Web pages with dashboards, forms, navigation and theme controls
- **Backend, database, frameworks and dependencies:** Not verified from the public page; confirm using the source repository before documenting these as implemented.

## Current Status & Limitations

CampusVoice is currently labeled as a local demo using fictional data, even though it is publicly hosted. The sign-in screen explicitly states that no passwords, OTPs, account verification or real messages are used. Dashboard statistics, institution details and sample tickets should not be interpreted as actual university records. Persistent storage, secure role-based authorization, live departmental delivery and end-to-end functionality have not been independently verified.

**Do not enter real personal information or confidential complaints into this demo.**

## Future Enhancements

- Verified email and phone authentication with secure sessions.
- Persistent database and server-side complaint management.
- Secure role-based access control and department-specific permissions.
- Real-time notifications and authenticated student–staff communication.
- Secure attachment uploads and privacy-preserving anonymous reporting.
- SLA monitoring, escalation rules and administrative audit trails.
- Accessibility, security and end-to-end testing before production deployment.

## Applications

Universities, engineering colleges, residential campuses and other educational institutions could adapt the proposed system for campus maintenance, academic grievance handling and student support.

## Contributing

Suggestions for improving accessibility, usability, security and complaint-management workflows are welcome. For a repository contribution, create a branch, implement and test your changes, and submit a pull request describing the improvements.

## License

No license was verified. Add an appropriate license to the repository before granting reuse or redistribution rights.

---

**CampusVoice — A digital approach to a more responsive, accountable and student-friendly campus.**
