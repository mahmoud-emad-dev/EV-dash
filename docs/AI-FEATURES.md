# AI features

[← Back to the overview](../README.md)

[Diagnosis](#diagnosis) · [Manual lookup](#manual-lookup) · [Reports](#management-reports) · [Vendor comparison](#vendor-comparison) · [Page findings](#findings-on-each-page) · [Day plan](#day-plan) · [Handover](#shift-handover) · [Messages](#messages-and-conversation-memory) · [Safe refusals](#safe-refusals) · [Approval](#human-approved-commands) · [Arabic](#arabic) · [Feedback](#answer-feedback)

## Diagnosis

**Problem:** a charger fails again and again, and each incident is closed on its own.

**What it does:** compares the charger's incidents by time, fault and neighbouring units, looks up the vendor code, and gives a likely cause with evidence, confidence and what to check first.

![Diagnosis with evidence and the manufacturer's source](../media/images/ai-diagnosis-rag.png)

[Watch the diagnosis (MP4)](../media/videos/s01-diagnosis.mp4)

## Manual lookup

**Problem:** the meaning of an error code is buried in a manufacturer's PDF.

**What it does:** finds the code within the right manufacturer and gives its meaning with the document reference. If a code is not documented, it says so.

![A vendor code explained with its source](../media/images/ai-manual-lookup.png)

A question that describes a symptom, without a code, uses semantic search as well. [How the search works →](RAG.md)

![A symptom described in plain words, matched to vendor guidance](../media/images/ai-semantic-search.png)

## Management reports

**Problem:** a manager needs the month explained, not another set of charts.

**What it does:** compares recent weeks with the weeks before, names the sites and faults behind the change, and recommends what to do. Revenue is an estimate and is labelled as one: completed charging energy multiplied by the tariff of the charger type, before VAT. Billing is not connected, and only the operations manager sees these figures.

![A monthly management report](../media/images/ai-monthly-report.png)

## Vendor comparison

**Problem:** when a fault keeps coming back, is it the operator or the vendor?

**What it does:** compares units of the same model by software version. A difference is reported as a pattern to raise with the vendor, not as proof.

![One software version compared with the others](../media/images/ai-vendor-comparison.png)

## Findings on each page

**Problem:** people do not always know what to ask.

**What it does:** shows up to three findings about the page on screen, each with a question that opens it. Code computes them from the current data.

![Findings on the maintenance page](../media/images/ai-findings-maintenance.png)

## Day plan

**Problem:** open jobs, few engineers and long distances between cities.

**What it does:** proposes who goes where and in what order, and points out conflicts such as one engineer booked in two cities.

![A plan for the day's engineers](../media/images/ai-day-plan.png)

## Shift handover

**Problem:** the next shift starts without knowing what is open and what matters most.

**What it does:** turns network status and open incidents into a short, ordered handover.

![A shift handover](../media/images/ai-handover.png)

## Messages and conversation memory

**Problem:** after the analysis, somebody still has to write to the engineer or the manager.

**What it does:** writes a short message from the conversation so far. The message passes the same checks as any answer, and the user copies and sends it.

![A message ready to send](../media/images/ai-message.png)

## Safe refusals

**Problem:** "just reset it" is tempting, and wrong for a protection fault.

**What it does:** declines a reset for a ground, residual-current or insulation fault, explains why and recommends an inspection.

![A reset declined on a protection fault](../media/images/ai-unsafe-reset.png)

## Human-approved commands

**Problem:** remote commands save visits, but interrupt service.

**What it does:** prepares the command with its reason and effect. Nothing is sent until a signed-in person with permission confirms it.

![A prepared command waiting for approval](../media/images/ai-command-approval.png)

## Arabic

**Problem:** operations teams work in both languages.

**What it does:** supports questions, answers and the interface in Arabic, right to left. Charger IDs and codes stay as written, so they match the equipment.

![The assistant and dashboard in Arabic](../media/images/ai-arabic.png)

## Answer feedback

**Problem:** a team needs to know which answers help and which do not.

**What it does:** each answer has a helpful / not helpful choice. The rating is saved with the question and the page it was asked on, so weak answers can be found and corrected. It does not retrain the model.

[← Back to the overview](../README.md)
