# orqelaris.

**Intelligent Enterprise Workspace** · *Everything in Harmony.*

![Orqelaris sign-in](screenshots/login.png)

Orqelaris is an internal staff workspace that combines Generative AI, retrieval-augmented generation (RAG) and controlled business workflows. Employees describe a problem in plain English or Malay; the assistant finds the relevant company policy, drafts a structured request and submits it only after the employee confirms. Managers approve, IT support resolves, and administrators manage accounts, rules and security, with every step audited.

> **Source code is private.** This repository is a public showcase only: features, architecture, screenshots and test results. The code is available to programme assessors on request.

Individual capstone project, *Generative AI for Industry 4.0* (SHRDC), by Muhammad Samir Syazwan bin Jafri. All data shown is synthetic.

---

## Highlights

- **AI assistant with citations.** Answers policy questions only from approved documents and cites the source; says so when it does not know.
- **Request drafting with explicit confirmation.** The AI extracts fields (device, issue, location, asset type, quantity, justification), asks for anything missing and shows a draft. Nothing is submitted until the user confirms; retries never create duplicates.
- **English and Malay.** The assistant replies in the language the user writes in; the privacy notice has an EN/BM switch.
- **Human approval, deterministic rules.** The AI cannot approve, change roles or reset passwords. Routing and state changes follow configurable backend rules.
- **Secure accounts.** No public registration. Admins create accounts from an approved roster with expiring one-time passwords and a forced change at first sign-in. Re-verification (password or authenticator code) for sensitive admin actions.
- **Privacy (PDPA).** IC numbers, card numbers, phone numbers and emails are masked before anything reaches the AI provider.

## Features by role

| Role | What they can do |
| --- | --- |
| Employee | Chat with the assistant, submit IT support and equipment requests, track them on a timeline, rate the service, see assigned equipment |
| Manager | Approve or reject department requests with remarks, delegate approvals while on leave |
| IT support | Work queue sorted by SLA urgency, asset inventory, resolution notes |
| IT manager | IT operations analytics: SLA performance, workload, waiting times, recommendations, written summary |
| Administrator | Roster import, accounts, rules, SLA targets, knowledge base, activity and security logs, AI metrics and cost, system health and backups |

Across the app: Ctrl+K global search, in-app and email notifications with preferences, a team availability calendar showing who is online or on leave, customisable dashboards and a built-in guide for new users.

## Screenshots

All screenshots are from a local demo copy with synthetic data.

| | |
| --- | --- |
| ![Employee dashboard](screenshots/dashboard-employee.png) Employee dashboard (My work) | ![New-user guide](screenshots/header-guide.png) Built-in guide for new users (header "i") |
| ![AI assistant](screenshots/assistant.png) AI assistant | ![Privacy notice before the first chat](screenshots/assistant-privacy-notice.png) Short privacy notice before the first chat |
| ![Request detail](screenshots/request-detail.png) Request detail: progress, SLA, timeline and rating | ![Search](screenshots/search.png) Ctrl+K search |
| ![Support dashboard](screenshots/dashboard-support.png) IT support dashboard | ![Support queue](screenshots/support-queue.png) Support queue sorted by SLA urgency |
| ![Approval inbox](screenshots/approvals.png) Manager approval inbox | ![IT operations](screenshots/it-overview.png) IT manager: operations overview |
| ![Assets](screenshots/assets.png) Asset inventory | ![Asset detail](screenshots/asset-detail.png) Asset detail with QR label and history |
| ![Availability](screenshots/availability.png) Team availability: who is online or on leave | ![Availability guide](screenshots/availability-guide.png) Calendar key in its "i" guide |
| ![Administration overview](screenshots/admin-overview.png) Administration overview | ![Users](screenshots/users.png) Users with today's status |
| ![Roster](screenshots/roster.png) Approved staff roster | ![Re-verification](screenshots/step-up.png) Re-verification before a sensitive action |
| ![SLA targets](screenshots/sla-targets.png) SLA targets | ![Satisfaction](screenshots/satisfaction.png) Satisfaction report |
| ![Security and activity](screenshots/security-logs.png) Security and activity log | ![System health](screenshots/system-health.png) System health and backups |
| ![Privacy notice in Malay](screenshots/privacy-malay.png) Privacy notice in Bahasa Melayu | ![Profile](screenshots/profile-notifications.png) Profile, password and sessions |
| ![Mobile](screenshots/mobile-dashboard.png) Mobile layout | |

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|same origin| N[Nuxt 4 web app]
    N -->|/api proxy| F[FastAPI backend]
    F --> P[(PostgreSQL<br/>users, requests, audit)]
    F --> R[(Redis<br/>rate limits, jobs)]
    F --> C[(Chroma<br/>policy search)]
    F --> O[OpenAI-compatible model]
    F -.redacted traces.-> L[Langfuse]
```

**AI workflow (one LangGraph graph):**

```mermaid
flowchart LR
    A[Message] --> M[Mask personal data] --> I[Classify intent]
    I --> RT[Retrieve authorised policy]
    RT --> X[Extract fields] --> V[Validate]
    V -->|missing| Q[Ask a question]
    V -->|complete| D[Show draft]
    D -->|user confirms| S[Backend submits + audits]
```

The model only suggests. The backend checks every permission, rule and state change on its own.

## Technology

Nuxt 4 / Vue · Python / FastAPI / Pydantic · LangGraph / LangChain · OpenAI-compatible API · Chroma · PostgreSQL · Redis · Langfuse · Docker Compose · GitHub Actions

## Results (measured, not estimated)

| Check | Result |
| --- | --- |
| Automated backend tests | **530 passed** (AI tested with a scripted fake model, no network) |
| AI evaluation (70 cases, 10 in Malay) | Intent 67/70 (96%), grounded answers 14/14, field extraction 20/20 |
| Local load test (4 workers, 10–50 virtual users) | 0 errors, about 80–99 requests/s |
| Access control and duplicate-submission tests | All pass (role, department, ownership and assignment checks; retried and concurrent confirmations create one request) |

Limitations: the evaluation set is small and developer-written, so real-world accuracy will be lower; load tests ran on a laptop, not production hardware; security monitoring is application-level, not a full SIEM.

## Contact

Assessors who need access to the private source repository can request it from the author.

© 2026 Muhammad Samir Syazwan bin Jafri. All rights reserved. See [LICENSE](LICENSE).
