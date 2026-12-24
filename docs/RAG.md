# Retrieval over vendor documents (RAG)

[← Back to the overview](../README.md)

Charger manufacturers describe the same fault in different ways. EVDash puts their fault information in one catalogue and cites the original document.

![A diagnosis with the manufacturer's document as its source](../media/images/ai-diagnosis-rag.png)

## What is indexed

| Content | Amount |
|---|---|
| Fault types in the catalogue | 57 |
| Indexed vendor fault entries | 238, from 9 manufacturers |
| Public documents cited by the passages | 20 |
| Searchable passages | 267 |
| Of these, from an Open Charge Alliance public document | 8 |
| Past cases | Read live from work orders and cleared incidents the user may open; not stored in the index |

## Three searches, one answer

```mermaid
flowchart LR
    Q[Question] --> E[Exact vendor code]
    Q --> B[BM25<br/>text search]
    Q --> S[Semantic search<br/>embeddings]
    E --> R[Combined ranking]
    B --> R
    S --> R
    R --> C[Passages with<br/>source and location]
```

| Search | Best for |
|---|---|
| **Exact code** | A code from the charger. It is matched within its own manufacturer, because the same code can mean different things to different vendors. An exact match comes first |
| **BM25** | Technical terms that appear in the document |
| **Semantic** | A symptom described in everyday words, which may share no terms with the manual |

![A symptom described in plain words, matched to vendor guidance](../media/images/ai-semantic-search.png)

## Rules for citations

- Each source shows its document and, where available, the section or page.
- The assistant can cite a document only if the search returned it for that question.
- An undocumented code is reported as undocumented. The assistant does not guess its meaning.

![A vendor code explained with its source](../media/images/ai-manual-lookup.png)

## Validation

Manual lookup is part of the [20 regression scenarios](ANSWER-CHECKS.md). The semantic layer was checked on a small set of showcase questions: 12 everyday questions that avoid the manual's wording, 7 in English and 5 in Arabic.

| | Right fault type first | In the top 3 | English, top 3 | Arabic, top 3 |
|---|---|---|---|---|
| Keyword search (BM25) | 1 of 12 | 3 of 12 | 3 of 7 | 0 of 5 |
| Hybrid search | 5 of 12 | 7 of 12 | 5 of 7 | 2 of 5 |

Four unrelated questions returned nothing, as they should. The settings were adjusted once after the first run (which gave 5 and 6), so this is not a blind test, and Arabic remains the weaker language. This is a focused check, not a retrieval benchmark.

[← Back to the overview](../README.md)
