# AutoPulse: AI-assisted customer feedback triage

**Group project case study · Evidence Anya**

AutoPulse is a customer-feedback triage system for a multi-location car-care and auto-repair business. An n8n workflow scores each piece of feedback with AI, routes it to the right queue, drafts replies for negative feedback and keeps customer records up to date. Staff work from an Airtable dashboard that shows the volume, location and status of feedback.

AutoPulse was built as a group project. Two implementations were produced: my individual prototype, which used Google Sheets, and a group implementation built on **Airtable, n8n and Gmail**. The group selected the Airtable implementation as the final version because it was more detailed. **This case study presents the group implementation as the final system**, with my individual prototype described separately in [section 8](#8-my-individual-prototype).

> **Status:** The group implementation was demonstrated on 1 October 2026. It is not currently running. Workflow files, credentials and the underlying data are not published.

![AutoPulse architecture: Airtable triggers start an n8n workflow that records visits and customers, scores feedback with AI, routes it to one of four queues, drafts replies and sends Gmail messages; staff use an Airtable dashboard](docs/architecture.svg)

---

## Contents

1. [The problem](#1-the-problem)
2. [Purpose and intended users](#2-purpose-and-intended-users)
3. [Project team and my contributions](#3-project-team-and-my-contributions)
4. [The automation workflow](#4-the-automation-workflow)
5. [Sentiment and severity scoring](#5-sentiment-and-severity-scoring)
6. [Routing, drafting and human oversight](#6-routing-drafting-and-human-oversight)
7. [The dashboard](#7-the-dashboard)
8. [My individual prototype](#8-my-individual-prototype)
9. [Technologies](#9-technologies)
10. [Implementation status](#10-implementation-status)
11. [Security, limitations and next steps](#11-security-limitations-and-next-steps)

---

## 1. The problem

A car-care business with several locations collects feedback after customer visits. The volume grows faster than staff can read it, and the feedback is not equally urgent:

- **Serious complaints** need fast attention.
- **Ordinary negative feedback** needs a considered, private reply.
- **Positive feedback** is an opportunity for a public response.

Reading everything by hand is slow, and urgent complaints get buried. The challenge is to use AI for the reading, scoring and sorting while keeping the business in control of how it responds.

## 2. Purpose and intended users

AutoPulse turns incoming feedback into sorted queues, with AI scores, a routing decision and, for negative feedback, a drafted reply.

| User | What AutoPulse gives them |
|---|---|
| **Operations or location manager** | Escalated complaints separated from routine feedback, with a severity score |
| **Customer-service staff** | AI-drafted replies for negative feedback, organised by queue |
| **Business owner** | Feedback volume and routing outcomes by location |

## 3. Project team and my contributions

AutoPulse was developed collaboratively. The workflow, Airtable base and dashboard described in sections 4 to 7 are the **group's** implementation.

**My contributions**

| Area | Contribution |
|---|---|
| **Individual prototype** | Designed and built an AI-assisted feedback management dashboard prototype, translating business requirements into system specifications, automation workflows and an interactive user interface. Iteratively refined the implementation through feedback and improvements to align the solution with its intended functionality. See [section 8](#8-my-individual-prototype) |
| **Workflow design (individual prototype)** | Designed and built the n8n workflow for my prototype: AI scoring, routing, reply drafting and a webhook API that the dashboard calls with a shared secret, with Google Sheets as the data store |
| **System specification and safety rules (individual prototype)** | Wrote the product and API specification for my prototype, including its data model, seven API actions, human-approval rules and the requirement to keep credentials on the server |
| **Group implementation** | Participated in the group's development of the Airtable, n8n and Gmail implementation selected as the final version |

## 4. The automation workflow

The group's n8n workflow has two parts, both started by Airtable triggers.

**Feedback intake and customer records**

1. An Airtable trigger starts the workflow.
2. Fields are prepared and the visit record is updated.
3. The workflow looks up the customer. If they already exist, their record is updated; if not, a new customer record is created.
4. A Gmail step sends a message.

**AI scoring, analysis and routing**

1. An Airtable trigger starts the scoring flow.
2. An AI step scores the feedback.
3. The workflow looks up the customer record.
4. A code step ("Score and Route") processes the AI output.
5. An If check follows. Records on its false branch are marked **Need human review**.
6. Records on its true branch go to a rules-based switch, which routes the feedback to **Ready to post**, **Private Queue** or **Escalate** (details in [section 6](#6-routing-drafting-and-human-oversight)).

Execution logs from the demonstration show successful workflow runs completing in roughly 2 to 15 seconds.

The workflow's prompts, routing thresholds and credentials are not published.

## 5. Sentiment and severity scoring

The AI step produces a **sentiment score** and a **severity score** for each piece of feedback, which are stored on the feedback record and shown in the record view. Two records from the demonstration data:

| Route | Sentiment score | Severity score |
|---|---|---|
| Escalated | -1.0 | 0.9 |
| Private Queue | -0.6 | 0.3 |

In these examples, more negative sentiment and higher severity correspond to escalation. The exact thresholds the routing uses are set in the workflow's "Score and Route" step and are not reproduced here.

## 6. Routing, drafting and human oversight

### Routes

| Route | What the workflow does |
|---|---|
| **Ready to post** | Updates the feedback record's status. No reply is drafted, and nothing is posted automatically |
| **Private Queue** | Updates the feedback status, increments the customer's negative-feedback count, drafts a reply with AI and saves it to the record |
| **Escalate** | Updates the feedback status, updates the customer's feedback count, drafts a reply with AI, saves it to the record and then sends a Gmail message |
| **Need human review** | Marks the record for a person to review (records on the If check's false branch) |

### Demonstration results

The demonstration processed **26 feedback records across three locations**:

| Location | Ready to post | Private Queue | Escalated | Total |
|---|---|---|---|---|
| Lagos | 2 | 1 | 3 | 6 |
| Abuja | 4 | 4 | 5 | 13 |
| Port Harcourt | 1 | 2 | 4 | 7 |
| **Total** | **7** | **7** | **12** | **26** |

No records were routed to Need human review in this run.

![Pivot table of routing outcomes by location: 7 ready to post, 7 private queue, 12 escalated, 26 in total](assets/screenshots/routing-by-location.png)

### Human oversight

- **Private Queue replies are drafted and saved, not sent.** They stay on the record for staff to review.
- **Positive feedback is not posted automatically.** The Ready to post branch only updates the record's status.
- **Some records go straight to a person.** Records on the If check's false branch are marked Need human review instead of being routed.
- **The workflow sends email automatically in two places:** at the end of the intake flow, and after an escalated reply is saved. These messages are sent without a separate approval step in the workflow.

## 7. The dashboard

The group's dashboard is built as an Airtable interface over the project's Airtable base. It shows:

- the total feedback count;
- feedback by location, with a location filter;
- lists of feedback by route (Ready to post, Private Queue, Escalate, Need review);
- a pivot table of routing outcomes by location;
- a record view with the feedback, scores and drafted reply.

![AutoPulse feedback dashboard: total count of 26 and feedback by location](assets/screenshots/dashboard-overview.png)

![The dashboard filtered to a single location, showing 13 feedback records](assets/screenshots/dashboard-location-filter.png)

![Pivot table of routing outcomes for a single location: 4 ready to post, 4 private queue, 5 escalated](assets/screenshots/routing-single-location.png)

## 8. My individual prototype

Before the group selected its final version, I built a separate AutoPulse prototype. Its source code is kept in a private repository.

| Part | What it does |
|---|---|
| **n8n workflow** | AI scoring for sentiment, severity and confidence, with an explanation; routing to five queues (Ready to Post, Private Queue, Manager Alert, Repeat Customer Escalation, Needs Human Review); reply drafting; manager alerts |
| **Data store** | Google Sheets |
| **Web dashboard** | Overview, Feedback and Alerts views, built with React and TypeScript through AI-assisted development that I directed from my specification |
| **Server-side proxy** | The dashboard calls a server function, which adds a shared secret and forwards requests to the workflow. The secret never reaches the browser |
| **Human approval** | Nothing is posted or sent from the dashboard without a person's action. Drafts are labelled "DRAFT — NOT SENT", irreversible actions need confirmation, and every action is recorded against a named person |
| **Failure handling** | Missing AI scores are shown as "—" or "Not analysed", never as 0, so a failed analysis can't look like a low-severity complaint |

**Status:** the demo environment for this prototype has expired. It has no dashboard sign-in, no automated tests and no allowlist of permitted actions at the proxy, and its webhook secret needs rotating before any reuse.

## 9. Technologies

| Area | Group implementation | My individual prototype |
|---|---|---|
| Workflow automation | n8n | n8n |
| AI | AI scoring and reply drafting steps in n8n | AI scoring and reply drafting steps in n8n |
| Data store | Airtable | Google Sheets |
| Email | Gmail | — |
| Interface | Airtable interface | React, TypeScript, TanStack Start, Tailwind CSS, TanStack Query, Recharts |

## 10. Implementation status

| Capability | Status |
|---|---|
| Feedback intake, customer lookup and create/update | Implemented in the group workflow |
| AI sentiment and severity scoring | Implemented in the group workflow |
| Routing to four queues | Implemented in the group workflow; demonstrated on 26 records |
| AI reply drafts for Private Queue and Escalate | Implemented in the group workflow |
| Gmail messages | Implemented in the group workflow, at two points; recipients and message content are not documented here |
| Airtable dashboard | Implemented by the group |
| Live deployment | Not currently running |
| Approval step before escalation emails; documented routing thresholds; automated tests | Not implemented |

## 11. Security, limitations and next steps

### Security and privacy

- No credentials, workflow files or customer data are published in this repository.
- Screenshots were chosen to exclude customer names and email addresses.

### Known limitations

| Limitation | Impact |
|---|---|
| Escalation emails are sent without a separate approval step | A misjudged escalation can trigger an email without a person checking it first |
| Routing thresholds aren't documented outside the workflow | Routing decisions are hard to review or audit |
| No automated tests or evaluation set | The accuracy of scoring and routing isn't measured |
| Demonstrated on a small sample (26 records) | Performance at real feedback volume is unknown |

### Next steps

1. Add a human approval step before any customer-facing email.
2. Document the routing thresholds and the reasoning behind them.
3. Build a labelled test set and compare AI routing against human judgement.
4. Track how often staff edit AI drafts, as a measure of draft quality.
5. Bring my prototype's safeguards into the group version: clear draft labelling, confirmation for irreversible actions, and visible handling of failed AI analysis.

---

*AutoPulse is a portfolio project. This case study contains no customer data, credentials, service addresses or workflow files.*
