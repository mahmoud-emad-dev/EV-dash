# Answer checks and evaluation

[← Back to the overview](../README.md)

A language model writes well, but it can invent a number or sound too certain. EVDash splits the work: **code finds the facts, the model explains them, and code checks the result.**

![An answer with the evidence and sources behind it](../media/showcase/full/03-copilot-diagnosis.webp)

## What is checked

| Check | What it stops |
|---|---|
| **Numbers** | A number that is not in the fact sheet. Rounding and simple unit changes are allowed |
| **Chargers** | A charger ID that is not in the fact sheet |
| **Sites** | One site's percentage given to another site |
| **Direction** | In reports, a measure described as rising when it fell, or the other way round |
| **Sources** | A source that was not retrieved. It is removed from the answer |
| **Confidence** | A level higher than the evidence allows |
| **Safety** | A reset advised for a protection fault, or a claim that an action was carried out |
| **Status** | A claim that all is normal while chargers are faulted or offline |

A rejected answer goes back to the model once with the reason. If it fails again, or the model is unavailable, code writes the answer from the same facts. When an answer appears step by step, each part is checked before it is shown.

Exact code lookups, refused commands and requests for items outside the user's access are answered by code, without the model.

## Access comes before the check

The assistant reads through the operations API with the signed-in user's own permissions. Data outside their sites is not in the fact sheet, so the model cannot reveal it.

![A request outside the client's own sites](../media/showcase/gallery/access-limits.webp)

## Evidence sets the confidence

| What the data shows | Highest confidence |
|---|---|
| A symptom, but no documented code or shared pattern | Low |
| One software version fails much more often than the others | Medium |
| A documented vendor code | Medium, or high after three or more repeats |
| Chargers at one site lose contact within minutes of each other | High, for a shared network or power problem |
| Very weak mobile signal before one charger loses contact | High, for a signal problem |

![An answer that states what the data cannot confirm](../media/showcase/gallery/uncertainty.webp)

A reader can ask how a conclusion was reached.

![The evidence behind a conclusion](../media/showcase/gallery/answer-feedback.webp)

## Evaluation

**20 of 20 regression scenarios passed**, in English and Arabic. They cover:

- diagnosis and vendor code lookup
- reports, compared with figures read again from the API
- command proposals and unsafe requests
- questions outside the user's access

The run also confirms that no command was sent. Some scenarios are answered by code alone, as described above.

**Limits.** This is an internal set, used while building the assistant and run on a controlled network dataset. It is not an independent benchmark and does not measure accuracy on a real network. The checks stop unsupported numbers and unsafe advice. They cannot prove that every sentence is the best reading of the facts, which is why sources and evidence are shown.

[← Back to the overview](../README.md)
