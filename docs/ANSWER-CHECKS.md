# Answer checks and evaluation

[← Back to the overview](../README.md)

A language model writes well, but it can invent a number or sound too certain. EVDash splits the job: **code finds the facts, the model explains them, and code checks the result.**

## The checks

| Check | What it prevents |
|---|---|
| **Numbers** | A number that is not in the fact sheet |
| **Sites and chargers** | An unknown charger ID, or one site's percentage given to another |
| **Sources** | A citation to a document that was not retrieved |
| **Confidence** | A level higher than the evidence allows. Code sets the limit |
| **Safety** | A reset advised for a protection fault, or a claim that an action was carried out |
| **Access** | Information about sites outside the user's scope |

If an answer fails, the model gets one chance to correct it. After that, code writes the answer from the same facts.

![A reset declined on a protection fault, with the reason](../media/images/ai-unsafe-reset.png)

## Evidence decides the wording

| What the data shows | What the assistant may conclude |
|---|---|
| The same fault, at the same hour, on neighbouring chargers | A shared cause at the site is likely |
| Two chargers lose contact in the same minute | One network or power problem at the site: one visit, not two |
| One software version fails much more often than the others | A pattern to raise with the vendor, not proof |
| A protection fault that no longer clears | Keep the unit out of service and inspect it; no reset |

## Evaluation summary

**20 of 20 regression scenarios passed**, in English and Arabic. They cover:

- diagnosis and manual lookup
- reports
- command proposals
- unsafe requests
- questions outside the user's access

No command was sent during the run.

This is an internal set, used while building the assistant and run on simulated data. It is not an independent benchmark, and it does not measure accuracy on a real network. Semantic retrieval has [its own check](RAG.md#validation).

[← Back to the overview](../README.md)
