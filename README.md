# SSoT-Lite

## Project Overview
SSoT-Lite is a proof of concept (PoC) of the operational backbone for Coretex Hub, a startup concept I developed in 2025. The goal: to provide scalable operational infrastructure and workflow automation for micro-SMBs or self-employed professionals who face operational complexity but lack resources to manage it themselves.

Coretex was designed to act as both operator and technology partner, handling processes for client companies through proprietary solutions and intellectual capital (Coretex IP). An expert network can be engaged on-demand for projects requiring specialized knowledge or advanced complexity.

The project is built on a Single Source of Truth (SSoT) architecture: each type of data has exactly one authoritative home, every other tool refers to it instead of keeping its own copy, and changes are recorded so the full chronology of a project can be traced. The aim is to stop the inter-layer data errors that build up when forms, spreadsheets, the CRM and task boards each hold their own version of the truth.

***

## Status

| Layer | Status |
| --- | --- |
| Tool layer (forms, CRM records and fields, Jira project, Trello boards, Obsidian vault with versioned protocols) | Configured and tested end to end with my own sample data |
| AI layer (matching, validation, sync, export agents) | Designed (roles, inputs, decision rules), not built or tested |
| Real users | None: no real clients or experts went through the flow |
| Venture | Never formally launched; paused at the end of 2025 when I took on an operations and systems role in a digital agency |

***

## Business Model (Concept)
Micro and small businesses often need several specialists (designer, developer, copywriter, accountant) but can't afford to hire each of them separately. Coretex combined two ways of delivering that work:

> **Built by Coretex:** automations, integrations and custom applications. Each delivered solution becomes a reusable blueprint or template (Coretex IP), licensed to other clients or offered to network experts to improve their own work.

> **Delivered by the expert network:** early-career freelancers and small studios who can't yet command market rates. They get a steady flow of projects from Coretex's client base at close to zero acquisition cost, and a growing share of the fee as they complete more projects. Clients get access to several experts at a price they can afford.

> **One brief, one coordinator:** experts working on the same client project share one brief and a project coordinator, so deliverables support each other (copy written for the same SEO strategy the website uses) instead of being delivered in isolation. This grew out of an earlier idea of mine: independent freelancers delivering one client project together.

> **Pricing concept:** Value Creation Fee (fixed fee for building the solution), Performance Fee (a share of the value delivered, measured by TS-ROI) and Hybrid Retainer (monthly maintenance and access to experts).

**TS-ROI (Time Savings ROI):** the money value of time the client, usually the owner, gets back, compared with the cost of the work.

All of the above are business hypotheses. None of them was tested with real clients or experts.

***

## Key Components
The tools were chosen on purpose as the cheapest and fastest way to test the process logic before writing any code, not as a production stack. The target form is a central data hub on a dedicated platform (e.g. Airtable) connected to the client's systems through an iPaaS layer.

> Google Forms - Used for collecting consultation data from clients.

> Google Sheets - Aggregates operational data between system layers.

> HubSpot CRM - Master Record; authoritative register for clients, projects and experts, including fee terms and expert verification status (E&O insurance expiry date, signed contract).

> Jira - Task execution and value measurement: time tracking, throughput and TS-ROI fields; status gates keep a task locked until the required data is complete.

> Trello - Coretex team operations hub: entry point for project data (price, fees, SOW, contracts), document repository and request queue.

> Obsidian - Stores versioned business logic and protocols (Coretex IP) as plain-text files that AI agents could later read; edit access limited to a single trusted maintainer.

***

## How It Works

**Tool layer (built and tested with sample data):**

> Consultation data flows from Google Forms to the CRM, where client and project records are created.

> Expert vetting and credentialing run as status gates: an expert can't be assigned to a Jira task until the vetting is approved, E&O insurance is valid, the contract is signed and an expert ID exists.

> Project validation: both contracts (client and expert) and the key fee fields must be complete before the Jira task is unlocked.

> At the end of a project, Jira data (time tracking, throughput) is exported as proof of the delivered value and archived with the project, adding to the client's portfolio as a traceable project record.

**AI layer (designed, not built):**

> An AI model analyses project details and matches experts using profile data, then notifies every matching expert.

> The first expert who accepts reserves the project; work starts only after terms are agreed, documents are signed and readiness is confirmed, at which point the expert gets the full Jira brief.

> AI agents check expert documentation for completeness and consistency.

> One AI agent routinely exports Jira metadata (CSV/XML) for auditing, historical integrity and cloud archiving.

***

## AI Agent System (Designed, Not Built)
Each dataflow stage was to be supervised by a defined network of cooperating AI agents. Each agent's role and logic is encoded in Obsidian process files; agents would retrieve these rules at run time (RAG, Retrieval Augmented Generation) instead of relying on the model's memory, to keep decisions tied to the written rules and reduce cascading errors.

A supervising AI agent was to monitor data consistency across layers. Any issue pauses the workflow and generates a diagnostic report that identifies where and why the problem occurred, for swift debugging.

Design principle: fail closed. When data is missing or inconsistent, the system blocks and alerts instead of guessing. LLM output is not deterministic, so agents can't be the only safeguard: the status gates in the tools remain the hard control. That is why the tool layer was built and tested first.

***

## Core Features

> One authoritative source per data type across the entire project lifecycle.

> Status gates that block expert assignment and project start when legal, contract or fee data is missing.

> Validation of project documents in Trello against CRM and Jira records.

> Export and archiving of Jira data as proof of delivered value in the client's portfolio.

> Controlled versioning of business logic in Obsidian, readable for LLMs.

> TS-ROI (Time Savings ROI) calculation fields.

> Planned (AI layer): AI skill matching, automated consistency checks with diagnostic reports, scheduled metadata export.

***

## Scalability & Adaptability
The architecture is modular: each tool's role is defined by the data it is responsible for, not by the product itself, so the hub was designed to move to platforms like Airtable, Notion, Make or n8n without changing the process logic or losing history.

***

## Design Notes & Open Questions

> SSoT across several tools means one authoritative system per data type plus reconciliation between them. Reconciliation was meant to be the AI sync agent's job, which was never built, so in the PoC consistency relied on status gates and manual checks.

> One protocol allowed the sync agent to auto-correct mismatches between the CRM and Trello. For fee and contract data the safer default is to block and correct manually; this would need to be settled before building the agent.

> First-come-first-served assignment favours speed over best fit; vetting and credentialing levels were meant to limit that risk.

> Step 3.4 from diagrams lists "access keys" among the data on the Trello project card. The intent was a reference to the client's entry in the secure access repository from step 2.2, never keys stored in plain text, and the Trello board was meant for the Coretex team only. The original map doesn't spell this out, so in a build the card would hold only a link to the vault entry, with keys scoped per client and revoked after the project.

***

## Documentation
[`docs/`](docs/README.md) contains sample protocols (v1.0, October 2025): expert vetting, expert credentialing and SSoT updates. Each one defines fields, owning systems, decision conditions, error handling and field mapping between tools. They are a deliberate selection, not the complete project documentation, which stays private at this stage.

Process diagrams (2025 design, redrawn from the original mind maps):

- [From request to onboarding: overview](docs/2-request-to-onboarding-overview.png)
- [1. Value qualification & sales](docs/3-onboarding-sales-qualification.png)
- [2. Legal & operational protection](docs/4-onboarding-legal-protection.png)
- [3. Technical readiness](docs/5-onboarding-technical-readiness.png)
- [Initial consultation: decision process](docs/6-initial-consultation-decision-tree.png)

![From request to onboarding: overview](docs/2-request-to-onboarding-overview.png)

***

## License
© 2025 Coretex / InnovatiffPL – All rights reserved. This project is at the proof-of-concept stage, for research and validation only. Commercial usage or secondary process/code reuse requires the IP holder's written permission. Public information is for educational/conceptual purposes only.
