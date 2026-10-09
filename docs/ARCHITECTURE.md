# Architecture

[← Back to the overview](../README.md)

A high-level view. The source code is private, so internal details are left out.

```mermaid
flowchart TB
    CH[Chargers<br/>OCPP 1.6] <--> CS[Charging backend]
    CS <--> API[Operations API<br/>roles and access]
    API <--> DB[(PostgreSQL)]
    API <--> UI[Web app]
    API -- read only --> AS[AI assistant]
    KB[(Fault catalogue)] --> AS
    AS --> UI
```

| Part | Responsibility |
|---|---|
| **Charging backend** | Communicates with chargers over OCPP 1.6. Developed by a teammate |
| **Operations API** | Serves status, sessions, incidents and reports, and applies each user's role and sites |
| **AI assistant** | A Python service. Reads data and documents, writes checked answers and prepares commands |
| **Web app** | Next.js and React: dashboard, monitor boards, reports and the assistant, in English and Arabic |

## Decisions that matter

- **The assistant cannot send a command.** It returns a proposal. The web app sends it only after a person confirms, and the API checks their permission.
- **The assistant has no access of its own.** It reads with the user's sign-in, so it sees what they may see.
- **The product works without the model.** If the model is unavailable, code writes the answer from the same facts.
- **Unknown is not healthy.** A charger that has stopped reporting is counted as unknown time, not as available.

## The showcase environment

The operations API here serves a controlled network dataset: 182 chargers from four manufacturers at 32 sites, with 30 days of sessions, faults and work orders. A confirmed command is recorded there and does not reach a physical charger.

## Who built what

EVDash is a team project. Mahmoud Emad led the AI side and the product experience around it:

- the assistant: data tools, fact sheets, answer checks and safety rules
- retrieval over vendor documents: fault catalogue, search and citations
- analysis, management reports and command proposals with human approval
- evaluation scenarios in English and Arabic
- the direction of the dashboard, monitor boards and role-based views

The charging backend was developed by a teammate.

[AI features](AI-FEATURES.md) · [Technical retrieval](RAG.md) · [Answer checks](ANSWER-CHECKS.md) · [Gallery](GALLERY.md)

[← Back to the overview](../README.md)
