# When an AI answer misses the point

**Product case study · Conversation management for AI assistants**

A customer reports a failed transfer. The assistant explains how transfers work. Both messages are about transfers, but the customer still needs to know what happened to their money.

This case study proposes a review queue that lets support teams help the customer now and gives product teams a way to spot recurring failures.

> **Scope** · This is an anonymized product concept. The banking example is fictional. The workflow, acceptance criteria, and metrics are proposals. No customer data, internal systems, or production results are shown.

## The decision

Start with a queue of unresolved conversations. A dashboard can tell a product manager how often users repeat a question. A queue lets a support lead find the conversation, assign an owner, and check whether the customer got an answer.

The trade-off is review capacity. Sending every repeated question to a person can bury urgent cases. I would prioritize explicit requests for help and unresolved issues involving money, then sample lower-risk conversations for quality review.

## The review workflow

> **Customer** — “The transfer failed, but the money left my account. Should I try again?”
>
> **Assistant** — “To make a transfer, open Payments and select a recipient.”
>
> **Customer** — “I already did that. Where is the money?”

| Step | What the reviewer sees | Decision |
| --- | --- | --- |
| 1 · Detect | The customer repeats an unresolved question about a debit. | Flag for priority review even if there is no thumbs-down. |
| 2 · Triage | The answer describes a new transfer. The customer needs the status of an existing one. | Route the case to authorized support. Avoid suggesting another transfer. |
| 3 · Assign | The conversation has an owner, a reason, and a timestamp. | Keep the case open until support records an outcome. |
| 4 · Learn | Similar cases appear under the same topic. | Check whether the assistant lacked context, selected the wrong intent, or needed access to account-specific information. |

A handoff can be the right outcome. When a question requires verified account information, rewriting a help article alone won’t resolve it.

## What I would ship first

**User story** · As a support lead, I want to find unanswered questions and assign them to a reviewer so that urgent cases have a clear owner.

| Capability | Acceptance criterion |
| --- | --- |
| Review queue | A reviewer can filter by assistant, topic, date, feedback, and assignment status. Each result shows why it was flagged. |
| Human handoff | When two reviewers claim the same case, only one becomes the owner. The other sees who took it. |
| Resolution | Closing a conversation requires an outcome. Forwarding it to another team does not count as resolution. |
| Knowledge review | A reviewer can link several conversations to one knowledge gap without reopening resolved support cases. |
| Access control | A product manager can see aggregate counts without access to raw conversations. Only authorized reviewers can inspect the message history. |

**Later** · Add automated topic clustering and a broader analytics dashboard once reviewers agree on the tags and the team has enough labeled examples to evaluate them.

## How I would measure success

The primary measure is **confirmed resolution within 24 hours**. The 24-hour window is a proposed pilot definition, not an observed service level.

| Metric | Definition | What it helps diagnose |
| --- | --- | --- |
| Confirmed resolution | Conversations with a documented resolution within 24 hours ÷ all eligible conversations that started at least 24 hours ago | Whether users get an outcome, including those who never rate an answer |
| Repeat question rate | Conversations where the same intent recurs after an answer ÷ conversations with an answer | Answers that sound relevant but miss the request |
| Human handoff rate | Conversations transferred to a person ÷ eligible conversations | Changes in support demand and routing |
| Time to ownership | 90th percentile of time from flagging to first assignment, reported alongside the unassigned count | Whether the queue leaves urgent cases waiting |
| Negative feedback rate | Negative ratings ÷ all ratings, shown with the share of conversations rated | Dissatisfaction and possible response bias |

For the pilot, count each customer conversation once and exclude tests and spam. Keep unresolved and unknown outcomes in the denominator. Compare similar topics and risk levels so a change in traffic mix doesn’t look like an improvement.

## How I would test the decision

1. **Start in shadow mode.** Have two reviewers label a sample of flagged and unflagged conversations independently. Review disagreements and missed urgent cases before changing live routing.
2. **Pilot one topic.** Start with transfer-status questions. Keep the existing support path available and compare resolution, time to ownership, and missed urgent cases with the baseline.
3. **Decide whether to expand.** If handoffs fall while repeat questions rise, investigate missed escalations. If more cases reach support and resolution improves, check queue capacity before expanding.

[Back to Amin Faili’s profile](https://github.com/amin-faili)
