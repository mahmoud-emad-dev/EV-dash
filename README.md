# EVDash

**An operations dashboard for EV charging networks, with an AI assistant that explains faults, cites the manufacturer's manual and prepares the next step for a person to approve.**

[Film](#film) · [AI features](docs/AI-FEATURES.md) · [RAG](docs/RAG.md) · [Architecture](docs/ARCHITECTURE.md) · [Gallery](docs/GALLERY.md)

<a id="film"></a>

[![Watch EVDash diagnose a repeated charger fault](media/images/film-thumbnail.jpg)](media/videos/s01-diagnosis.mp4)

[Watch the film (MP4, 46 seconds)](media/videos/s01-diagnosis.mp4)

## One product, four roles

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="media/images/role-manager.png"><img src="media/images/role-manager.png" width="100%" alt="Operations Manager: monthly performance and recommendations"></a><br>
      <b>Operations Manager</b><br>Performance, repeated faults and site comparison
    </td>
    <td width="50%" valign="top">
      <a href="media/images/role-employee.png"><img src="media/images/role-employee.png" width="100%" alt="Operations Employee: network status and incident priorities"></a><br>
      <b>Operations Employee</b><br>Network status, priorities and shift handover
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="media/images/role-engineer.png"><img src="media/images/role-engineer.png" width="100%" alt="Maintenance Engineer: charger diagnosis with evidence"></a><br>
      <b>Maintenance Engineer</b><br>Diagnosis from charger events, history and manuals
    </td>
    <td width="50%" valign="top">
      <a href="media/images/role-client.png"><img src="media/images/role-client.png" width="100%" alt="Client Portal: the client's own sites"></a><br>
      <b>Client Portal</b><br>Availability, charging activity and energy at their own sites
    </td>
  </tr>
</table>

## Diagnosis with a source you can open

*"why does this one keep failing"* The answer connects the charger's fault history with its neighbours and cites the manufacturer's document.

[![A repeated fault explained, with the manufacturer's document as its source](media/images/ai-diagnosis-rag.png)](media/images/ai-diagnosis-rag.png)

## Ask for the report, then ask about it

Availability, energy, sessions and repeated faults, compared over time and followed by recommendations.

[![A monthly management report written from the network's data](media/images/ai-monthly-report.png)](media/images/ai-monthly-report.png)

## Engineering highlights

| | |
|---|---|
| **Hybrid retrieval (RAG)** | Exact vendor code, BM25 text search and semantic embeddings, over 267 passages with vendor fault codes from 9 manufacturers |
| **Code computes, the model explains** | Code reads the data and builds a fact sheet. The model writes only from that sheet |
| **Model answers are checked** | Code checks numbers, charger IDs, sources, confidence and safety rules. Access is enforced before the model runs |
| **Findings on each page** | What needs attention here, each with a question that opens it |
| **Planning** | Who goes where today, including an engineer booked in two cities |
| **Conversation memory** | *"ok write omar a message"* works without repeating the context |
| **Answer feedback** | Readers mark an answer as helpful or not, and the rating is saved with its question for review |
| **English and Arabic** | Questions, answers and a right-to-left interface |
| **Human-approved actions** | The assistant prepares a command. A signed-in person decides whether to send it |

```mermaid
flowchart LR
    Q[Question and page] --> P[Access check]
    P --> D[Operations data]
    P --> K[Hybrid search<br/>in manuals]
    D --> F[Fact sheet]
    K --> F
    F --> M[Model writes]
    M --> C[Checks]
    C --> A[Answer<br/>with sources]
```

**Built with:** Next.js, React, TypeScript, Python, Node.js, PostgreSQL, OCPP 1.6J

## My contribution

EVDash is a team project. I led the AI side and the product experience around it:

- the assistant: data tools, fact sheets, answer checks and safety rules
- the retrieval system: fault catalogue, vendor code mapping, search and citations
- AI analysis, management reports and command proposals with human approval
- evaluation scenarios in English and Arabic
- the direction of the dashboard, monitor boards and role-based views

A teammate developed the charging backend and its work with real charger data.

**Mahmoud Emad** · [GitHub](https://github.com/mahmoud-emad-dev)

## Explore

[AI features](docs/AI-FEATURES.md) · [RAG](docs/RAG.md) · [Answer checks and evaluation](docs/ANSWER-CHECKS.md) · [Roles](docs/ROLES.md) · [Architecture](docs/ARCHITECTURE.md) · [Full gallery](docs/GALLERY.md)

---

**About this Product & Engineering Showcase.** The screens use controlled showcase data from a simulated network of 182 chargers at 32 sites. The assistant passed 20 of 20 internal regression scenarios covering diagnosis, manual lookup, reports, command proposals, unsafe requests and access limits; this is not an independent benchmark. Semantic retrieval was checked separately: on 12 everyday questions, hybrid search placed the right fault type in its top 3 for 7, against 3 for keyword search alone; Arabic is the weaker language. The source code is private.
