# Retrieval over vendor documents (RAG)

[← Back to the overview](../README.md)

Vendors describe the same fault in different ways. EVDash brings published fault information into one catalogue and links each answer to its source.

![A vendor code with its published meaning and source](../media/screenshots/s12-exact-code.png)

## What is indexed

| Content | Amount |
|---|---|
| Searchable passages | 267 |
| Of these, vendor fault entries | 238, from 9 manufacturers |
| Of these, inspection procedures from vendor documents | 21 |
| Of these, passages from Open Charge Alliance documents | 8 |
| Public documents cited by these passages | 20 |
| Fault types in the catalogue | 57 |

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

![A symptom described in plain words, matched to published guidance](../media/screenshots/s13-symptom-search.png)

## Past cases

Closed work orders with a verified repair, and cleared incidents, are read live through the API. The user sees only cases they may open. A case without a recorded repair is labelled that way. At most two cases appear, so they do not push out the documents.

![A past case shown beside the published source](../media/screenshots/s14-past-case.png)

## Rules for citations

- A source can be cited only if the search returned it for that question.
- Each source shows its document and, where available, the section or page.
- An unknown code is reported as unknown. The assistant does not guess a meaning.
- A match on a description is presented as a lead, not a diagnosis.

## Validation

The final test uses 24 everyday symptom questions, 14 in English and 10 in Arabic. They were written and fixed without seeing the search or its glossary, and run once on the finished version.

| | Right type first | In the top 3 | English, top 3 | Arabic, top 3 |
|---|---|---|---|---|
| Keyword search | 4 of 24 | 8 of 24 | 5 of 14 | 3 of 10 |
| Hybrid search | 17 of 24 | 20 of 24 | 14 of 14 | 6 of 10 |

Unrelated questions that returned nothing, as they should: 6 of 6.

**Limits.** This is a small internal check, not a benchmark, and it measures retrieval only, not the final answer. It is separate from the questions used during development. The documents are in English, so Arabic questions depend on the glossary and semantic search and remain weaker.

[← Back to the overview](../README.md)
