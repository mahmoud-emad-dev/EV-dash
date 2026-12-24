# AI features

[← Back to the overview](../README.md)

[Diagnosis](#diagnosis) · [Vendor codes](#vendor-codes-and-symptoms) · [Reports](#reports-and-site-comparison) · [Vendors](#vendor-comparison) · [Daily work](#daily-work) · [Page findings](#findings-on-each-page) · [Follow-ups](#follow-up-questions-and-messages) · [Commands](#commands-with-human-approval) · [Arabic](#arabic) · [Feedback](#answer-feedback)

## Diagnosis

**Problem:** a charger fails again and again, and each incident is closed on its own.

**What it does:** compares the charger's incidents by fault and time of day, looks for the same fault on neighbouring units, compares software versions and looks up the vendor code. The engineer gets a likely cause, the evidence, a confidence level and an order of checks.

![A diagnosis beside the charger it is about](../media/screenshots/role-engineer.png)

An engineer can also ask about the OCPP messages behind an answer.

![Charger events around a failed session](../media/screenshots/s15-session-analysis.png)

When the data shows the symptom but not the cause, the answer says so.

![An answer that states what the data cannot confirm](../media/screenshots/s16-uncertainty.png)

## Vendor codes and symptoms

**Problem:** the meaning of a fault code is buried in a vendor's PDF.

**What it does:** finds the exact code and returns its published meaning with the source. A symptom described in plain words uses text and semantic search. Past cases from the team's own records can appear beside the documents. [How retrieval works](RAG.md)

![A vendor code with its published meaning and source](../media/screenshots/s12-exact-code.png)

## Reports and site comparison

**Problem:** a manager needs the month explained, not another set of charts.

**What it does:** reports sessions, energy, availability and estimated revenue, compares equal periods and ranks sites. The model explains the figures and recommends next steps. [How the figures are calculated](ANALYTICS-REPORTS.md)

![A monthly performance report](../media/screenshots/s01-monthly-report.png)

## Vendor comparison

**Problem:** when a fault keeps coming back, is it the operator or the vendor?

**What it does:** compares units of the same model by software version. A clear difference is described as a pattern to raise with the vendor, not as proof.

![One software version compared with the others](../media/screenshots/s04-vendor-analysis.png)

## Daily work

| Task | What the assistant does |
|---|---|
| **Plan the day** | Suggests who goes to which site, and points out an engineer with open work in two cities |
| **Shared outage** | Groups chargers at one site that lost contact in the same minute, so one visit is planned, not two |
| **Shift handover** | Lists what changed in the last 8 hours, what is open and what comes first |

![A plan for the day, by engineer and site](../media/screenshots/s05-engineer-plan.png)

## Findings on each page

**Problem:** people do not always know what to ask.

**What it does:** shows a few findings about the page on screen, each with a question that opens it. Code computes them from the user's own data, without calling the model.

## Follow-up questions and messages

**What it does:** uses the recent turns of the conversation to understand a follow-up such as *"write Omar a message"*. Facts still come from the data, not from the earlier text. The user copies and sends the message.

![A message written from the conversation](../media/screenshots/s21-memory-message.png)

## Commands with human approval

**Problem:** a remote command can save a visit, but it can also interrupt service or hide a real fault.

**What it does:** prepares the command with its reason and risk. Nothing is sent until a signed-in person confirms it, and the API checks their permission again.

![A prepared command waiting for a decision](../media/screenshots/s22-approval.png)

A reset is not proposed for a ground, residual-current, insulation, over-current or temperature fault, or while a vehicle is charging.

![A reset declined on a protection fault](../media/screenshots/s22-reset-refused.png)

## Arabic

Questions, answers and the interface work in Arabic, right to left. Charger IDs, codes and units stay as written, so they match the equipment.

![The assistant and dashboard in Arabic](../media/screenshots/s24-arabic.png)

## Answer feedback

A reader can mark an answer as helpful or not. The rating is saved with the question, the page and the reader's role, for a person to review. It does not retrain the model.

[← Back to the overview](../README.md)
