# Prompts and agent set-up

## 1. Steering prompt

The full brief given to the agent is in [`architect-prompt-challenge.md`](architect-prompt-challenge.md) (unchanged). The message that started the session:

> Follow the instructions in the Architect Prompt Challenge to solve the Track A for the case study. Create a repo on my github to submit the derivables. Don't make assumptions and check with me before making any decisions.

The last sentence is the important one: it turned every design choice and every gap in the scenario into a question to the candidate instead of an AI decision.

## 2. Reviewer agents

Three subagents were started in parallel after the first drafts. Each got the case-study PDF and the draft files, was told not to edit anything, and had not seen the drafting conversation. Prompts, verbatim apart from file paths:

**Distributed-systems reviewer**

> You are a sceptical senior distributed-systems engineer interviewing an architect candidate. Your job is to find weaknesses, not to validate. [...] Attack: booking consistency, idempotency, race conditions (two patients, same slot; claim expiry vs unknown state), timeouts after the practice system processed the booking, retry behaviour, change/cancel flows, eventual consistency of Booking's read copy, queue saturation and the per-practice call budget arithmetic, failure recovery, duplicate prevention during rollback. Also re-check every number against the PDF and recompute every calculation. Report at most 8 findings, most severe first. For each: the issue in 1-2 sentences, severity (high/medium/low), whether it needs an architectural change, a wording fix, or just an explicit assumption, and a concrete suggested fix of at most 2 sentences. Also list any number that is wrong or not supported by the PDF.

**Principal-architect reviewer**

> You are a sceptical principal architect and engineering leader reviewing an architect candidate's case-study submission. Your job is to find weaknesses, not to validate. [...] Attack: unnecessary complexity, whether 11 engineers (2 senior, 5 medior, 4 junior, one part-time on infrastructure, office-hours best-effort on-call) can build and run this in the timeline, the €70k budget, migration feasibility and the month-9 and month-18 states, data ownership clarity, service boundaries, whether the ADR really is the most expensive decision to reverse and follows the PDF's template, whether anything asked for in the PDF's Track A assignment is missing, whether anything out of scope was included, and whether the diagram is readable without explanation and consistent with the text. Check that no fact or number contradicts the PDF. [same report format]

**Security and reliability reviewer**

> You are a sceptical security and reliability reviewer (GDPR/AVG, NEN 7510, SRE background) [...] Attack: the audit log design, tamper resistance, medical content leaking into logs, traces, events, metrics labels, dead-letter queues or the feed to the monolith, production access, EU data residency including CDN/WAF and the data centre, the 99.9% availability target versus office-hours best-effort on-call, disaster recovery and backups, single-region risk, and Monday-morning failure scenarios including the Sunday vendor maintenance window overrunning and the Monday rollback procedure. [same report format]

**Second round, after my review.** Two reviewers re-read the revised drafts. One was told: "Focus above all on the BUDGET [...] Is the budget flagged honestly and clearly? Is the 'Budget by phase' section in A2 arithmetically right and consistent with the PDF? Does anything in the design obviously threaten the budget without saying so? [...] Do not ask for a cost model." Both were given the hard word caps and told that every fix must fit inside them.

## 3. Why the prompts are shaped this way

- Reviewers get a role, a list of things to attack and a fixed report format with a severity, so findings can be compared and triaged.
- "Do not edit any file" keeps the decision with the candidate.
- Each reviewer has a different remit so they do not repeat each other.
