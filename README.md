# orqelaris.

**Intelligent Enterprise Workspace** · *Everything in Harmony.*


https://github.com/user-attachments/assets/cbb8ec7f-4ee9-4433-aeb8-b07164df0383


Orqelaris is an internal staff workspace that combines Generative AI, retrieval-augmented generation (RAG) and controlled business workflows. Employees describe a problem in plain English or Malay; the assistant finds the relevant company policy, drafts a structured request and submits it only after the employee confirms. Managers approve, IT support resolves, and administrators manage accounts, rules and security, with every step audited.

> **Free to use, closed source.** Orqelaris may be installed and used free of charge under the [licence agreement](LICENSE). Copying, changing or redistributing it is not allowed. This repository holds no source code.

Individual capstone project, *Generative AI for Industry 4.0* (SHRDC), by Muhammad Samir Syazwan bin Jafri. All data shown is synthetic.

---

## Download

**[Download Orqelaris 1.0.0](https://github.com/Samir-syazwan/orqelaris-showcase/releases/download/v1.0.0/orqelaris-1.0.0.zip)** (zip, about 196 MB) · [All release files](https://github.com/Samir-syazwan/orqelaris-showcase/releases/tag/v1.0.0)

You need [Docker Desktop](https://www.docker.com/products/docker-desktop) on Windows or macOS, or Docker Engine on Linux, about 4 GB of free disk space, and an internet connection for the first start.

1. Unzip the download and start Docker.
2. In the unzipped folder, run the setup script:
   - Windows: `powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1`
   - macOS or Linux: `bash scripts/setup.sh`
3. Read the [licence agreement](LICENSE) and type `YES` to accept it. Your browser then opens the setup page, where you create the administrator account. An AI provider key is optional.

<details>
<summary>Check that the download is genuine (optional)</summary>

The result of the first command should match [`CHECKSUM.txt`](CHECKSUM.txt). For the signature check, first save [`orqelaris-signing-key.asc`](orqelaris-signing-key.asc) and [`orqelaris-1.0.0.zip.asc`](orqelaris-1.0.0.zip.asc) next to the zip.

```powershell
Get-FileHash .\orqelaris-1.0.0.zip -Algorithm SHA256
gpg --import orqelaris-signing-key.asc
gpg --verify orqelaris-1.0.0.zip.asc orqelaris-1.0.0.zip
```

Look for "Good signature" and this key fingerprint: `4537 2AF7 7869 5212 2F19 01F5 6C4B 3A65 84A5 F625`. GPG also warns that the key is not certified, because it is self-made.

</details>

## Highlights

- **AI assistant with citations.** Answers policy questions only from approved documents and cites the source; says so when it does not know.
- **Request drafting with explicit confirmation.** The AI extracts fields (device, issue, location, asset type, quantity, justification), asks for anything missing and shows a draft. Nothing is submitted until the user confirms; retries never create duplicates.
- **English and Malay.** The assistant replies in the language the user writes in; the privacy notice has an EN/BM switch.
- **Human approval, deterministic rules.** The AI cannot approve, change roles or reset passwords. Routing and state changes follow configurable backend rules.
- **Secure accounts.** No public registration. Admins create accounts from an approved roster with expiring one-time passwords and a forced change at first sign-in. Re-verification (password or authenticator code) for sensitive admin actions.
- **Guided first-run setup.** One command starts everything, then a short wizard creates the first administrator, connects an AI provider and chooses a Production or Demo workspace.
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

The images use synthetic people and data. The story images and the video run on simulated responses; the "More features" images come from a local demo copy.

### Setting up a new workspace

| | |
| --- | --- |
| ![Setup code](screenshots/01-setup.png) Setup code | ![First administrator](screenshots/02-first-admin.png) First administrator |
| ![AI provider and model](screenshots/03-ai-connection.png) AI provider and model | ![Production workspace: your own staff](screenshots/04-production.png) Production workspace: your own staff |
| ![Demo workspace: sample staff and policies](screenshots/05-demo.png) Demo workspace: sample staff and policies | ![Setup complete](screenshots/05a-ready.png) Setup complete |
| ![Creating an employee account](screenshots/05b-provision.png) Creating an employee account |  |

### A new employee

| | |
| --- | --- |
| ![Sign in](screenshots/06-sign-in.png) Sign in | ![First password change](screenshots/07-first-password.png) First password change |
| ![Getting started guide](screenshots/08-getting-started.png) Getting started guide | ![Dashboard with the guide hidden](screenshots/09-show-guide.png) Dashboard with the guide hidden |
| ![Privacy notice before the first chat](screenshots/10-privacy.png) Privacy notice before the first chat |  |

### One request, from draft to closure

| | |
| --- | --- |
| ![The AI drafts the request](screenshots/11-assistant-draft.png) The AI drafts the request | ![Submitted after confirmation](screenshots/12-submitted.png) Submitted after confirmation |
| ![Manager approval](screenshots/13-approval.png) Manager approval | ![IT support resolves it](screenshots/14-it-support.png) IT support resolves it |
| ![Closed request](screenshots/15-closed.png) Closed request |  |

### Operations and administration

| | |
| --- | --- |
| ![IT department overview](screenshots/16-it-overview.png) IT department overview | ![Demand and delivery](screenshots/17-demand.png) Demand and delivery |
| ![Support workload](screenshots/18-workload.png) Support workload | ![Administration overview](screenshots/19-administration.png) Administration overview |
| ![AI token usage](screenshots/20-usage.png) AI token usage | ![User management](screenshots/21-users.png) User management |

### More features

| | |
| --- | --- |
| ![Request detail: progress, SLA, timeline and rating](screenshots/request-detail.png) Request detail: progress, SLA, timeline and rating | ![Support queue, most urgent SLA first](screenshots/support-queue.png) Support queue, most urgent SLA first |
| ![Manager approval inbox](screenshots/approvals.png) Manager approval inbox | ![Re-verification before a sensitive action](screenshots/step-up.png) Re-verification before a sensitive action |
| ![Asset inventory](screenshots/assets.png) Asset inventory | ![Asset detail with QR label and history](screenshots/asset-detail.png) Asset detail with QR label and history |
| ![Team availability: who is online or on leave](screenshots/availability.png) Team availability: who is online or on leave | ![SLA targets](screenshots/sla-targets.png) SLA targets |
| ![Satisfaction report](screenshots/satisfaction.png) Satisfaction report | ![Security and activity log](screenshots/security-logs.png) Security and activity log |
| ![System health and backups](screenshots/system-health.png) System health and backups | ![Privacy notice in Bahasa Melayu](screenshots/privacy-malay.png) Privacy notice in Bahasa Melayu |

### On a phone

<p>
<img src="screenshots/22-mobile-sign-in.png" alt="Sign in" width="240">
<img src="screenshots/23-mobile-guide.png" alt="Guide" width="240">
<img src="screenshots/24-mobile-assistant.png" alt="Assistant, dark mode" width="240">
</p>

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
| Automated backend tests | **561 passed** (AI tested with a scripted fake model, no network) |
| AI evaluation (70 cases, 10 in Malay) | Intent 67/70 (96%), grounded answers 14/14, field extraction 20/20 |
| Local load test (4 workers, 10–50 virtual users) | 0 errors, about 80–99 requests/s |
| Access control and duplicate-submission tests | All pass (role, department, ownership and assignment checks; retried and concurrent confirmations create one request) |

Limitations: the evaluation set is small and developer-written, so real-world accuracy will be lower; load tests ran on a laptop, not production hardware; security monitoring is application-level, not a full SIEM.

## Licence

End-User License Agreement: see [LICENSE](LICENSE). Open-source components stay under their own licences.

© 2026 Muhammad Samir Syazwan bin Jafri. All rights reserved.
