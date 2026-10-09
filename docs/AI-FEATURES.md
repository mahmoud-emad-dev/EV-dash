# AI features

[← Back to the overview](../README.md)

[Diagnosis](#diagnosis) · [Vendor codes](#vendor-codes-and-symptoms) · [Reports](#reports-and-site-comparison) · [Vendors](#vendor-comparison) · [Daily work](#daily-work) · [Page findings](#findings-on-each-page) · [Follow-ups](#follow-up-questions-and-messages) · [Commands](#commands-with-human-approval) · [Arabic](#arabic) · [Feedback](#answer-feedback)

## Diagnosis

**Problem:** a charger fails again and again, and each incident is closed on its own.

**What it does:** compares the charger's incidents by fault and time of day, looks for the same fault on neighbouring units, compares software versions and looks up the vendor code. The engineer gets a likely cause, the evidence, a confidence level and an order of checks.

![A diagnosis beside the charger it is about](../media/showcase/full/08-role-engineer.webp)

An engineer can also ask about the OCPP messages behind an answer.

![What happened during a failed session, with its source](../media/showcase/gallery/session-analysis.webp)

When the data shows the symptom but not the cause, the answer says so.

![An answer that states what the data cannot confirm](../media/showcase/gallery/uncertainty.webp)

## Vendor codes and symptoms

**Problem:** the meaning of a fault code is buried in a vendor's PDF.

**What it does:** finds the exact code and returns its published meaning with the source. A symptom described in plain words uses text and semantic search. Past cases from the team's own records can appear beside the documents. [How retrieval works](RAG.md)

![A vendor code with its published meaning and source](../media/showcase/gallery/vendor-code.webp)

## Reports and site comparison

**Problem:** a manager needs the month explained, not another set of charts.

**What it does:** reports sessions, energy, availability and estimated revenue, compares equal periods and ranks sites. The model explains the figures and recommends next steps. [How the figures are calculated](ANALYTICS-REPORTS.md)

![A monthly performance report](../media/showcase/full/04-copilot-monthly-report.webp)

## Vendor comparison

**Problem:** when a fault keeps coming back, is it the operator or the vendor?

**What it does:** compares units of the same model by software version. A clear difference is described as a pattern to raise with the vendor, not as proof.

![One software version compared with the others](../media/showcase/full/05-copilot-pattern-analysis.webp)

## Daily work

| Task | What the assistant does |
|---|---|
| **Plan the day** | Suggests who goes to which site, and points out an engineer with open work in two cities |
| **Shared outage** | Groups chargers at one site that lost contact in the same minute, so one visit is planned, not two |
| **Shift start and handover** | Lists what changed in the last 8 hours, what is open and what comes first |

![A plan for the day, by engineer and site](../media/showcase/gallery/engineer-plan.webp)

## Findings on each page

**Problem:** people do not always know what to ask.

**What it does:** shows a few findings about the page on screen, each with a question that opens it. Code computes them from the user's own data, without calling the model.

![Findings and suggested questions when a conversation starts](../media/showcase/full/02-copilot-welcome.webp)

## Follow-up questions and messages

**What it does:** uses the recent turns of the conversation to understand a follow-up such as *"write Omar a message"*. Facts still come from the data, not from the earlier text. The user copies and sends the message.

## Commands with human approval

**Problem:** a remote command can save a visit, but it can also interrupt service or hide a real fault.

**What it does:** prepares the command with its reason and risk. Nothing is sent until a signed-in person confirms it, and the API checks their permission again.

![A prepared command waiting for a decision](../media/showcase/gallery/command-approval.webp)

A reset is not proposed for a ground, residual-current, insulation, over-current or temperature fault, or while a vehicle is charging.

![A reset declined on a protection fault](../media/showcase/gallery/reset-declined.webp)

## Arabic

Questions, answers and the interface work in Arabic, right to left. Charger IDs, codes and units stay as written, so they match the equipment.

![The assistant and the interface in Arabic](../media/showcase/gallery/arabic.webp)

## Answer feedback

A reader can mark an answer as helpful or not. The rating is saved with the question, the page and the reader's role, for a person to review. It does not retrain the model.

![A saved rating under an answer](../media/showcase/gallery/answer-feedback.webp)

How the parts fit together, and who built what: [Architecture](ARCHITECTURE.md)

[← Back to the overview](../README.md)
