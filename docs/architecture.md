# AutoPulse architecture (group implementation)

Technical detail behind the [case study](../README.md). This document describes the group's final implementation built on Airtable, n8n and Gmail, based on the workflow canvas and dashboard from the 1 October 2026 demonstration. It contains no credentials, workflow files, routing thresholds or customer data.

![AutoPulse architecture diagram](architecture.svg)

## Components

| Component | Role |
|---|---|
| **Airtable base** | Stores visit, feedback and customer records. Its triggers start the n8n workflow |
| **n8n workflow** | Two flows: feedback intake and customer records, and AI scoring, analysis and routing |
| **AI steps** | Score feedback for sentiment and severity, and draft replies for the Private Queue and Escalate routes |
| **Gmail** | Sends messages from two points in the workflow |
| **Airtable interface** | The staff dashboard: counts, location breakdown, route lists, pivot table, record view |

## Flow 1: feedback intake and customer records

```mermaid
flowchart LR
    T1[Airtable trigger] --> F[Edit fields] --> V[Update visit record] --> C[Find customer] --> X{Customer exists?}
    X -->|yes| U[Update customer record]
    X -->|no| N[Create customer record]
    U --> G1[Gmail: send message]
    N --> G1
```

## Flow 2: AI scoring, analysis and routing

```mermaid
flowchart LR
    T2[Airtable trigger] --> AI[AI scoring] --> C2[Find customer] --> SR["Score and Route<br/>(code step)"] --> IF{If check}
    IF -->|false| HR[Need human review:<br/>update record]
    IF -->|true| RF{Route feedback<br/>rules}
    RF --> RP[Ready to post:<br/>update record]
    RF --> PQ[Private Queue:<br/>update record] --> PN[Update customer<br/>negative-feedback count] --> PD[AI draft reply] --> PS[Save reply to record]
    RF --> ES[Escalate:<br/>update record] --> EN[Update customer<br/>feedback count] --> ED[AI draft reply] --> ESV[Save reply to record] --> G2[Gmail: send message]
```

## Route behaviour

| Route | Record update | Customer record | AI draft | Email |
|---|---|---|---|---|
| Ready to post | Status updated | — | No | No |
| Private Queue | Status updated | Negative-feedback count updated | Yes, saved to the record | No |
| Escalate | Status updated | Feedback count updated | Yes, saved to the record | Yes, sent after the draft is saved |
| Need human review | Marked for review | — | No | No |

## What is and isn't documented

| Documented here (from the workflow canvas and dashboard) | Not documented |
|---|---|
| The steps in each flow and the order they run in | The AI model and prompts |
| Which routes draft replies and which send email | The thresholds and logic inside "Score and Route" and the routing rules |
| Example scores: escalated −1.0 sentiment / 0.9 severity; private queue −0.6 / 0.3 | The condition the If check tests |
| Demonstration totals: 26 records; 7 ready to post, 7 private queue, 12 escalated | Who receives the two Gmail messages and what they contain |

## Design observations

- **Drafting is selective.** Only negative routes get AI-drafted replies; positive feedback is only re-labelled.
- **Customer history is kept up to date.** Each negative route updates a count on the customer record, which makes repeat complaints visible.
- **Escalation sends email without an approval step.** The Escalate branch sends a Gmail message straight after saving the draft. Adding human approval before any customer-facing email is the most important next improvement.
