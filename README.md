# EVDash: EV Charging Operations & Intelligence Platform

*Product & Engineering Showcase*

**Applied AI for charging operations: fault diagnosis, cited vendor documents and management reports, with code checking what the model writes.**

Charging networks mix many vendors, each with its own cryptic fault codes. Faults are often closed one by one, and a wrong guess can mean hours of driving to a site. EVDash helps the team see the pattern first.

<a id="film"></a>

![EVDash film: diagnosis, cited documents, reports and human approval](media/videos/evdash-film.webp)

*A 70-second tour, edited.* [Download it in full quality (MP4, 8 MB)](https://github.com/mahmoud-emad-dev/EV-dash/raw/main/media/videos/evdash-film.mp4)

## Diagnosis: from a fault code to a likely cause

*"Why does this one keep failing?"* The assistant compares the charger's events, earlier faults, neighbouring units and software version. It gives a likely cause, a confidence level limited by the evidence, and what to check first.

![The assistant opens with what it noticed, and a question is ready to send](media/screenshots/copilot-start.png)

[See the full answer with evidence and sources](media/screenshots/s11-diagnosis-copilot.png)

## Hybrid retrieval with sources you can open

```mermaid
flowchart TB
    Q[Question] --> E{Fault code<br/>given?}
    E -- yes --> X[Exact match]
    E -- no --> H[BM25 + semantic search<br/>combined ranking]
    X --> C[Passages with sources]
    H --> C
```

The index holds 267 passages from 20 public documents. An unknown code is reported as unknown, not guessed.

[![A symptom described in plain words, matched to published guidance](media/screenshots/s13-symptom-search.png)](media/screenshots/s13-symptom-search.png)

| 24 new everyday questions, right fault type in the top 3 | Result |
|---|---|
| Keyword search | 8 of 24 |
| Hybrid search | 20 of 24 |

A small blind check: the questions were written without seeing the search. Arabic is the weaker language. [Method and limits](docs/RAG.md#validation)

## Analytics: code calculates, the model explains

Equal periods, estimated revenue, downtime and site ranking are computed before the model is called. [How each figure is calculated](docs/ANALYTICS-REPORTS.md)

[![A monthly performance report with estimated revenue and recommendations](media/screenshots/s01-monthly-report.png)](media/screenshots/s01-monthly-report.png)

## One assistant, four roles

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="media/screenshots/role-manager.png"><img src="media/screenshots/role-manager.png" width="100%" alt="Operations Manager: Network performance, estimated revenue, sites and vendors"></a><br>
      <b>Operations Manager</b><br>Network performance, estimated revenue, sites and vendors
    </td>
    <td width="50%" valign="top">
      <a href="media/screenshots/role-employee.png"><img src="media/screenshots/role-employee.png" width="100%" alt="Operations Employee: What is open, what comes first, what to hand over"></a><br>
      <b>Operations Employee</b><br>What is open, what comes first, what to hand over
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="media/screenshots/role-engineer.png"><img src="media/screenshots/role-engineer.png" width="100%" alt="Maintenance Engineer: Charger events, history and the vendor document"></a><br>
      <b>Maintenance Engineer</b><br>Charger events, history and the vendor document
    </td>
    <td width="50%" valign="top">
      <a href="media/screenshots/role-client.png"><img src="media/screenshots/role-client.png" width="100%" alt="Client: Status and use of their own sites, nothing else"></a><br>
      <b>Client</b><br>Status and use of their own sites, nothing else
    </td>
  </tr>
</table>

## Checked answers, human decisions

- **Numbers and charger IDs** must exist in the fact sheet.
- **Confidence** cannot exceed the limit set by the evidence.
- **Resets** are not proposed for protection faults such as ground or residual current.
- **A rejected answer** is corrected once. After that, code writes it from the same facts.
- **Commands** are only prepared. A person with permission confirms them.

**20 of 20 internal regression scenarios passed**, in English and Arabic. [Checks and evaluation](docs/ANSWER-CHECKS.md)

## My contribution

EVDash is a team project. I led the AI side and the product experience around it:

- the assistant: data tools, fact sheets, answer checks and safety rules
- retrieval over vendor documents: fault catalogue, search and citations
- analysis, management reports and command proposals with human approval
- evaluation scenarios in English and Arabic
- the direction of the dashboard, monitor boards and role-based views

The charging backend was developed by a teammate.

**Mahmoud Emad** · [GitHub](https://github.com/mahmoud-emad-dev)

**Built with:** Next.js, React, TypeScript, Python, Node.js, PostgreSQL, OCPP 1.6

## Documentation

[AI features](docs/AI-FEATURES.md) · [Retrieval](docs/RAG.md) · [Analytics and reports](docs/ANALYTICS-REPORTS.md) · [Answer checks](docs/ANSWER-CHECKS.md) · [Roles](docs/ROLES.md) · [Architecture](docs/ARCHITECTURE.md) · [Gallery](docs/GALLERY.md)

---

**About the data.** The network shown here is simulated: 182 chargers at 32 sites in Saudi Arabia, with 30 days of activity. Vendor meanings come from public documents. Approved commands are recorded in this environment and do not reach a physical charger. The test results are from our own small sets, not an independent benchmark. The source code is private. See [NOTICE](NOTICE.md).
