# Retrieval over vendor documents (RAG)

[← Back to the overview](../README.md)

Vendors describe the same fault in different ways. EVDash brings published fault information into one catalogue and links each answer to its source.

![A vendor code with its published meaning and source](../media/showcase/gallery/vendor-code.webp)

## What is indexed

- published fault codes from eight manufacturers, with their documented meaning
- inspection procedures from vendor documents
- guidance from Open Charge Alliance documents

A passage enters the index only if it has a documented meaning or procedure and a public source.

## How a search works

```mermaid
flowchart TB
    Q[Question] --> E{Fault code<br/>given?}
    E -- yes --> X[Exact match, plus<br/>vendor procedures]
    E -- no --> B[BM25 text search]
    E -- no --> S[Semantic search]
    B --> F[Rank fusion]
    S --> F
    X --> R[Up to 5 passages<br/>with sources]
    F --> R
```

| Step | What it does |
|---|---|
| **Exact code** | Finds the code as written. When the manufacturer is known, only its documents are searched, because the same code can mean different things |
| **Text search (BM25)** | Finds technical terms that appear in the document |
| **Semantic search** | Finds passages with a similar meaning, even when they share no words with the question |
| **Everyday wording** | One plain description per fault type, in English and Arabic, helps match how people talk. It is used for matching only and is never cited |
| **Rank fusion** | Combines both lists by position. A passage below a set similarity is removed |

If the semantic service is slow or unavailable, keyword search answers alone and the reader is told that the match may be weak.

![A symptom described in plain words, matched to published guidance](../media/showcase/gallery/symptom-search.webp)

## Past cases

Closed work orders with a verified repair, and cleared incidents, are read live through the API. The user sees only cases they may open. A case without a recorded repair is labelled that way. At most two cases appear, so they do not push out the documents.

![What matches an earlier case, and what differs](../media/showcase/gallery/past-case.webp)

## Rules for citations

- A source can be cited only if the search returned it for that question.
- Each source shows its document and, where available, the section or page.
- An unknown code is reported as unknown. The assistant does not guess a meaning.
- A match on a description is presented as a lead, not a diagnosis.

## Limits

Search quality is checked internally with everyday symptom questions, separate from the ones used during development. The vendor documents are in English, so Arabic symptom questions are the weaker case. A match on a description is always shown as a lead, not a diagnosis.

[← Back to the overview](../README.md)
