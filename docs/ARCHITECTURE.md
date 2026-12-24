# Architecture

[← Back to the overview](../README.md)

A high-level view of the product. Internal details are left out because the source code is private.

```mermaid
flowchart TB
    CH[Chargers<br/>OCPP 1.6J] <--> CS[Charging backend]
    CS --> DB[(Operations data)]
    DB --> API[Operations API<br/>roles and access]
    API --> UI[Web app<br/>English and Arabic]
    API -- read only --> AS[AI assistant]
    KB[(Fault catalogue<br/>and vendor documents)] --> AS
    AS --> UI
    UI -- approved commands --> API
    API --> CS
```

| Part | Responsibility |
|---|---|
| **Charging backend** | Communicates with chargers over OCPP 1.6J. Developed by a teammate |
| **Operations data** | Status, sessions, telemetry and faults, shared by every screen and answer |
| **Operations API** | Serves the web app and applies each user's role and scope |
| **AI assistant** | Reads data and manuals, writes checked answers and prepares commands |
| **Web app** | Dashboard, monitor boards, reports and the assistant panel |

## Decisions that matter

- **The assistant cannot send a command.** A signed-in person approves it, and the operations API checks their permission.
- **Access comes before the model.** Data outside the user's scope is never placed in the prompt.
- **The product works without the model.** If the model is unavailable, code writes the answer from the same facts.
- **Unknown is not healthy.** A charger that has not reported is shown as unknown, not as available.

## The showcase environment

A simulator with the same API replaces the charging backend and database: 182 chargers from four manufacturers at 32 sites, with 30 days of sessions and faults. It supplies every screen in this repository.

[← Back to the overview](../README.md)
