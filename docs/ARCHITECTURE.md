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

In this showcase, a simulator provides the operations API: 182 chargers from four manufacturers at 32 sites, with 30 days of sessions, faults and work orders. A confirmed command is recorded there and does not reach a physical charger.

[← Back to the overview](../README.md)
