# Data Governance Assistant (Agentic RAG)

An AI agent that answers data governance questions from a telecom database
and policy documents, with safety rules enforced in code and human approval
for sensitive actions.

> All data is fictional and randomly generated. No real customer data is used.

## What it does
- Answers numeric questions from a SQLite database (customers, subscriptions, billing).
- Answers policy questions from documents (retention, access, vendor sharing, PII) using RAG.
- Blocks access to personal data and explains how to request it.
- Creates access tickets only after a human approves.

## Architecture
```mermaid
flowchart TD
    U[User question] --> L[LLM node]
    L -->|tool call| R{Route}
    R -->|safe tool| A[Action node]
    R -->|create_ticket| H[Human approval]
    A --> L
    H --> L
    L -->|no tool call| E[Final answer]
```
Built with LangGraph (state graph, conditional edges, interrupt + checkpointer)
and LangChain components (model, tools, text splitter, vector store).

## Tools
| Tool | Purpose | Safeguard |
|---|---|---|
| `run_sql_readonly` | Numbers and lists from the database | SELECT only, one statement, PII columns blocked, no `SELECT *`, read-only connection, 50-row limit |
| `search_policies` | Retrieve policy passages (RAG) | Returns the source file with each passage |
| `check_pii` | Find which columns hold personal data | Checks column names and values |
| `create_ticket` | Open a data access request | Requires human approval, parameterized SQL |

**Design principle:** the LLM proposes, the code decides. Safety rules live in code, not only in the prompt.

## RAG design
Load policy files, chunk (350 characters, 60 overlap), embed
(`text-embedding-3-small`), store in an in-memory vector store, retrieve top 3.

## Evaluation
A golden set of 15 questions checks: correct tools used, correct facts in the
answer (ground truth computed from the database), no personal data in any output,
and no change to the database.

| Version | Score |
|---|---|
| Baseline | 12 / 15 |

Failures found: two were agent errors (it guessed `'canceled'` and `'overdue'`
instead of the stored `'Cancelled'` and `'Overdue'`), one was a weak test pattern.

## Limitations
- Fictional, small dataset; in-memory vector store (lost on restart).
- Dense retrieval only in the agent; hybrid retrieval (dense + sparse) with Qdrant was tested separately.
- Approval is a console prompt, not a real workflow.

## Next steps
Connect the agent to Qdrant hybrid search, add LangSmith tracing, and expose it as an API.
