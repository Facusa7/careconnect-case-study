# Mission: CareConnect Architecture Case Study — Track A

## 1. Your role

Act as a Principal Software Architect with extensive experience in:

- Designing and evolving high-traffic distributed systems.
- Modernising legacy monoliths using incremental migration strategies.
- Domain-Driven Design, bounded contexts, and data ownership.
- High-availability booking and transaction-processing systems.
- Event-driven architectures and asynchronous processing.
- Cloud-native infrastructure, scalability, resilience, and observability.
- GDPR/AVG and security requirements in regulated environments.
- Architecture decisions in small and medium-sized engineering organisations.
- Cost optimisation and pragmatic technology choices.

You are working as the architect of CareConnect, a fictional Dutch healthcare-booking platform.

Your task is to solve the attached case study, Track A: The Architect.

**Source document:** `Case-study pack, Track A.pdf`

Read the entire document before starting. Treat the case study as the source of truth. Do not invent requirements, constraints, or business figures.

You should approach this assignment as if your work will be reviewed by two experienced software engineers who will challenge your architecture, assumptions, technical decisions, and migration strategy.

Your output must demonstrate the thinking of a strong Principal Engineer / Software Architect, not simply the ability to produce an impressive architecture diagram.

---

## 2. Mission and objectives

The board has asked:

How does CareConnect evolve from its current architecture to four times its current load within 18 months, without breaking booking functionality?

You must design an architecture and migration strategy that:

1. Supports the expected traffic and growth.
2. Protects booking consistency and correctness.
3. Handles slow and rate-limited external practice systems.
4. Maintains the required availability and booking confirmation targets.
5. Eliminates unnecessary dependencies on the legacy monolith.
6. Establishes clear service and data ownership.
7. Can be implemented and operated by the existing 11 engineers.
8. Remains within the €70,000 monthly infrastructure budget.
9. Keeps patient data in the EU and satisfies the stated GDPR and NEN 7510 requirements.
10. Allows migration without downtime during practice opening hours.

Do not optimise for architectural sophistication.

Optimise for:
- Reliability.
- Simplicity.
- Incremental delivery.
- Operational sustainability.
- Clear ownership.
- Reversibility where possible.
- Cost-effectiveness.

Every significant architectural decision must have an explicit rationale and trade-off.

---

## 3. Strict working constraints

The original assignment explicitly limits the work to 2–3 hours, with an absolute maximum of 3 hours.

Follow that constraint.

Do not expand the scope unnecessarily.

The deliverables have the following length limits:

| Deliverable | Maximum length |
|---|---|
| A1. Architecture and data ownership | 1.5 pages of notes, approximately 750 words, plus one diagram |
| A2. Migration strategy | 1.5 pages, approximately 750 words |
| A3. Architecture Decision Record | 1 page, approximately 500 words |
| A4. AI workflow | 1 page, approximately 500 words, plus supporting attachments |
| README | Short navigation and assumptions |

The assignment explicitly excludes:
- Writing or running application code.
- Selecting a specific cloud provider.
- Frontend architecture and frontend release processes.
- Practice information system implementation details.
- Pricing and commercial contracts.
- Team organisation and hiring.
- Medical-device regulation.
- A full service catalogue.
- A second ADR.
- A detailed cost model.
- A catalogue of technologies to avoid.

Do not include these topics unless a short assumption is necessary.

**Important:** More documentation does not mean a better submission. Keep the deliverables concise, specific, and technically defensible.

---

## 4. Phase 1 — Understand the scenario and extract constraints

Before designing anything, extract all relevant facts from the PDF.

Create an internal requirements and constraints matrix covering:

- Current architecture.
- Target architecture.
- Current traffic.
- Target traffic.
- Peak traffic.
- Seasonal traffic.
- Booking throughput.
- External vendor limitations.
- Availability requirements.
- Booking confirmation requirements.
- Data protection requirements.
- Infrastructure costs.
- Team constraints.
- Migration deadlines.
- Legacy data dependencies.

Identify the hard requirements separately from assumptions.

Pay particular attention to these figures:

| Metric | Today | Target |
|---|---:|---:|
| Connected practices | 1,100 | 2,500 |
| Registered patients | 1.8m | 4.5m |
| Normal weekday bookings | 45,000 | 120,000 |
| Monday bookings | 80,000 | 200,000 |
| Peak edge requests/sec | 900 | 4,000 |
| Peak bookings/sec | 8 | 30 |
| Read-to-write ratio | 100:1 | 100:1 |
| Seasonal campaign requests/sec | — | 6,000 |
| Infrastructure budget/month | €45,000 | €70,000 |

Additional critical constraints:

- A booking requires 3–6 calls to the external practice system.
- The slowest vendor responds at 2.5 seconds at p95.
- Two vendors limit requests to 5 calls/second per practice.
- One vendor has a Sunday maintenance window that sometimes extends into Monday.
- Booking confirmation must happen within 60 seconds in 99% of cases.
- Booking availability must be 99.9% monthly during weekdays from 07:00 to 18:00.
- Medical appointment reasons must never appear in application logs or traces.
- Every patient-data read or change must be audited.
- Audit logs must be retained for five years.
- Production access must be personal, time-limited, and audited.
- Patient data must remain in the EU.

Do not overlook the distinction between edge requests per second and actual bookings per second.

Do not assume the external practice systems can scale with CareConnect.

### Quantitative validation

Perform and document the calculations that materially influence your design.

At a minimum:

1. Calculate the average booking throughput during the Monday peak window using the stated booking volume and distribution.
2. Compare that throughput with the busiest-minute peak of 30 bookings/sec.
3. Calculate the approximate number of availability searches per second at peak using the 100:1 ratio.
4. Evaluate the potential external vendor call volume at 30 bookings/sec, considering 3–6 calls per booking.
5. Evaluate how per-practice rate limits constrain throughput.
6. Consider the 6,000 requests/sec seasonal campaign separately from the normal Monday peak.
7. Consider the impact of quiet nights on autoscaling and cost optimisation.

Clearly distinguish:
- Values explicitly provided by the case study.
- Values calculated from those inputs.
- Assumptions introduced to fill missing information.

Do not present estimates as guaranteed capacities.

---

## 5. Phase 2 — Design the target architecture

Create one target architecture diagram representing the system at 18 months.

Use Mermaid or another text-based diagramming format.

The diagram must be understandable without requiring an explanation.

It must show:

### Entry points and edge

- Web/mobile clients.
- Insurer application integration.
- Edge protection and traffic management.
- API gateway or BFF.
- Rate limiting and request protection.

### Core domain capabilities

Evaluate the existing domain services:

- Availability.
- Booking.
- Onboarding.

Decide whether these boundaries should remain, evolve, or be reorganised.

Avoid creating unnecessary microservices.

### Data stores and ownership

Show:
- Patient data.
- Practice data.
- Availability data or cache.
- Booking data.
- Onboarding data.
- Audit data.

Clearly indicate the system of record and which service owns writes.

### Event-driven integration

Show:
- Event bus.
- Event producers and consumers.
- Asynchronous workflows.
- Retry handling.
- Dead-letter handling where appropriate.

Explain what belongs on the event bus and what must remain synchronous.

### Practice-system integration

Show:
- Six vendor adapters.
- The external practice information systems.
- Vendor-specific throttling.
- Failure isolation.
- The data-centre boundary, if it still exists.

### Infrastructure boundary

Make the cloud and data-centre boundaries explicit.

The architecture should illustrate whether the colocation environment is still required at month 18.

### Architecture principles

Apply the following principles:

1. Each domain service has clear data ownership.
2. No service directly accesses another service's database.
3. Avoid distributed transactions.
4. Avoid dual writes.
5. Prefer asynchronous communication when immediate consistency is not required.
6. Preserve synchronous confirmation semantics for bookings.
7. External practice systems remain authoritative for the actual booking confirmation.
8. Design for partial failures.
9. Prefer managed infrastructure where it reduces operational burden.
10. Keep the architecture understandable and operable by a small engineering team.

Do not blindly apply these principles. Explain any exception.

---

## 6. Phase 3 — Design the booking flow in detail

This is one of the most important parts of the assignment.

Describe the complete booking journey at peak load.

Walk through:

1. Patient requests available appointments.
2. Availability service retrieves or refreshes available slots.
3. Patient selects a slot.
4. Booking request enters the Booking service.
5. Booking service validates the request.
6. Booking service interacts with the relevant practice-system adapter.
7. The practice system confirms or rejects the booking.
8. Booking service records the result.
9. The patient receives confirmation.
10. Relevant events are published for downstream consumers.

Explicitly address the following technical concerns:

### Consistency and correctness

- How do you prevent double bookings?
- What happens when two patients request the same slot simultaneously?
- How do you handle a timeout when the external system may have processed the booking?
- How do you distinguish a failed booking from an unknown booking outcome?
- How do you handle retries without creating duplicate bookings?
- What is the role of idempotency keys?
- What happens if the practice system confirms a booking but CareConnect fails before persisting the response?
- How are booking changes and cancellations handled?

Do not assume that a database transaction inside CareConnect can guarantee consistency with an external practice system.

### Synchronous versus asynchronous processing

Explain the boundary carefully.

The patient must not be told a booking is confirmed until the practice system confirms it.

Evaluate whether the flow should:

- Remain synchronous end to end.
- Use a synchronous request with bounded waiting.
- Use asynchronous processing with a pending confirmation state.
- Combine these approaches.

Any pending state must preserve the contractual requirement of confirmation within 60 seconds for 99% of cases.

Explain how the patient is informed if confirmation is delayed, rejected, or cannot be established.

### External system resilience

Evaluate:

- Per-practice rate limiting.
- Vendor-specific concurrency limits.
- Circuit breakers.
- Timeouts.
- Bounded retries with backoff and jitter.
- Bulkheads.
- Queue backpressure.
- Dead-letter queues.
- Reconciliation of uncertain outcomes.

Do not retry non-idempotent operations blindly.

Explain how one unhealthy practice system is prevented from affecting unrelated practices.

---

## 7. Phase 4 — Solve the availability scaling problem

Availability searches are approximately 100 times more frequent than bookings.

This is a major architectural consideration.

Develop a strategy to handle 4,000 edge requests/sec during the Monday peak and seasonal spikes of 6,000 requests/sec.

Evaluate:

- Caching.
- Cache invalidation.
- TTL strategies.
- Read replicas or read models.
- Request coalescing.
- Autoscaling.
- Horizontal scaling.
- CDN or edge caching where appropriate.
- Protection against cache stampedes.
- Stale availability data.
- Vendor API protection.

The design must balance performance against booking correctness.

**Important distinction:**

Availability is indicative. A slot returned by the Availability service is not necessarily reserved.

The practice system's confirmation is what makes a booking real.

Make that distinction explicit throughout the architecture.

Explain how the system handles an availability result that becomes stale between the search and the booking request.

Avoid promising strong consistency for cached availability if the external vendors cannot provide it.

---

## 8. Phase 5 — Establish data ownership

Provide a concise ownership table.

For each service, state exactly which data it alone writes.

Consider:

- Patient service / patient data ownership.
- Practice service / practice data ownership.
- Availability service.
- Booking service.
- Onboarding service.
- Audit service.

You may retain existing boundaries or propose changes, but justify them.

Explicitly address the current architectural problem:

The Booking service currently reads patient and practice data directly from the monolith's database over a private cloud-to-data-centre link.

Explain:

1. Why this is problematic.
2. Which service becomes the owner of each data domain.
3. How Booking obtains the information it needs.
4. How the transition happens without disrupting existing bookings.
5. Whether a local read model or replicated projection is appropriate.
6. How consistency is maintained.

Avoid introducing an excessive number of services simply to achieve database separation.

### Audit ownership

Define where access logs are written.

The audit mechanism must support:

- Who accessed or changed patient data.
- What action occurred.
- When it occurred.
- Five-year retention.
- Tamper-resistant storage and controlled access.
- EU data residency.

Distinguish security/audit logs from application logs and distributed traces.

Never log appointment reasons or medical content.

---

## 9. Phase 6 — Design the migration path

Use an incremental migration strategy.

Evaluate the Strangler Fig pattern and explain why it is appropriate for this particular situation.

You must provide a phased migration plan.

Use three major milestones:

### Phase 1: Before month 9

Prepare the system for the insurer launch.

Consider:
- Establishing clear data ownership.
- Removing direct Booking-to-monolith database dependencies.
- Completing the remaining vendor adapters.
- Introducing reliable integration boundaries.
- Improving booking reliability.
- Implementing observability and audit capabilities.
- Validating capacity.
- Migrating additional practices incrementally.

State what is live at month 9.

### Phase 2: Months 9–18

Scale to the full target load.

Consider:
- Insurer traffic onboarding.
- Progressive migration of practices.
- Gradual migration of legacy capabilities.
- Increasing operational confidence.
- Load and failure testing.
- Eliminating remaining monolith dependencies.

State what is live at month 18.

### Phase 3: Months 18–24

Address the colocation contract decision.

Explain whether to renew or end the contract and what technical evidence must support that decision.

### Migration mechanics

Explicitly address:

- How practices are selected for migration.
- How traffic is routed between old and new systems.
- How feature flags or routing controls are used.
- How data is migrated.
- How consistency is maintained.
- How migration is monitored.
- How a migration step is rolled back.

### Single source of truth

This is critical.

Explain which system owns a booking while both systems are operational.

Do not introduce uncontrolled dual writes.

Establish an explicit ownership rule, ideally at the practice level, so a practice's bookings are handled by one authoritative booking path at a time.

Explain how the routing mechanism enforces this.

### Monday rollback

Describe a concrete rollback scenario.

For example:

A newly migrated group of practices experiences increased booking failures on Monday morning.

Explain:
1. How the problem is detected.
2. How the affected practices are identified.
3. How new booking traffic is redirected safely.
4. How in-flight bookings are handled.
5. How duplicate bookings are prevented.
6. How reconciliation happens.
7. What must be true before the old path can resume ownership.

A rollback must not simply mean changing a routing flag without considering transactions already in progress.

---

## 10. Phase 7 — Infrastructure, reliability and operations

Keep this section focused on decisions that materially influence the architecture.

The platform must be supportable by eleven engineers, with no dedicated SRE team and only part-time infrastructure support.

Consider:

### Availability and resilience

- Multi-availability-zone deployment.
- Health checks.
- Graceful degradation.
- Dependency isolation.
- Failure recovery.
- Backup and restore.
- Disaster recovery assumptions.
- Database resilience.
- Event bus resilience.

### Observability

Define the minimum operational signals:

- Booking success rate.
- Booking confirmation latency.
- External vendor latency.
- External vendor error rate.
- Queue depth and queue age.
- Rate-limit utilisation.
- Availability cache hit ratio.
- Database saturation.
- Service saturation.
- End-to-end request tracing.

Identify the most important alerts.

Ensure that medical content never enters logs, metrics labels, traces, or alert payloads.

### Cost

The architecture must fit within €70,000/month at target load.

Do not produce a detailed cost model.

Instead, explain the architectural choices that make this achievable.

Consider:
- Autoscaling.
- Managed services.
- Cache efficiency.
- Workload isolation.
- Quiet-night scale-down.
- Avoiding unnecessary always-on infrastructure.
- The cost of maintaining the data centre alongside the cloud.

Explicitly acknowledge any areas where cost remains uncertain and would need validation.

---

## 11. Phase 8 — Produce one Architecture Decision Record

Select the most expensive architectural decision to reverse.

Choose the decision based on long-term consequences, not convenience.

Possible candidates include:
- Establishing service-level data ownership and eliminating shared database access.
- Selecting the booking consistency and integration model.
- Establishing the practice-system integration boundary.
- Choosing the migration and routing strategy.

Select ONE.

Use exactly this template:

# ADR-1: [Short decision statement]

**Status:** Proposed

**Context:** Facts and constraints that force this decision now.

**Decision:** One clear paragraph describing what will be done.

**Alternatives considered:**
- Alternative 1 and why it lost.
- Alternative 2 and why it lost.
- Additional alternative if genuinely relevant.

**Consequences:**
- What becomes easier.
- What becomes harder.
- What the team now has to operate and maintain.

**How we will know it was wrong:**
- Measurable signals.
- Thresholds or warning signs.
- When the decision will be reviewed.

Maximum one page.

Avoid generic statements. The ADR must reflect the actual CareConnect constraints.

---

## 12. Phase 9 — Critically challenge your own solution

Before finalising the documents, switch roles.

Act as two experienced engineers interviewing the candidate.

Your objective is to find weaknesses, not to validate your own architecture.

Perform at least three review passes.

### Review A: Distributed systems engineer

Challenge:
- Booking consistency.
- Idempotency.
- Race conditions.
- Distributed transactions.
- External system timeouts.
- Retry behaviour.
- Eventual consistency.
- Queue saturation.
- Failure recovery.
- Duplicate booking prevention.

### Review B: Principal Architect / Engineering leader

Challenge:
- Architectural complexity.
- Team capabilities.
- Cost.
- Migration feasibility.
- Data ownership.
- Service boundaries.
- Operational burden.
- Time-to-market.
- Whether the design solves the actual business problem.

### Review C: Security and reliability reviewer

Challenge:
- GDPR.
- NEN 7510.
- Audit logging.
- Sensitive information in telemetry.
- Production access.
- Data residency.
- Availability requirements.
- Disaster recovery.
- Monday morning failure scenarios.

For every significant issue found:

1. Explain the issue.
2. Assess its severity.
3. Determine whether it requires an architectural change or an explicit assumption.
4. Update the deliverables where appropriate.

Do not silently change the architecture to satisfy every criticism. Preserve deliberate trade-offs.

---

## 13. Phase 10 — Prepare for the architecture interview

The submission will be discussed in a 45-minute interview.

Prepare a separate interview-preparation document that is NOT part of the formal submission unless explicitly requested.

It should contain:

### A. The 10 decisions I should be able to defend

Identify the most important architectural decisions.

For each:
- What I decided.
- Why.
- What alternative I rejected.
- What the trade-off is.
- What evidence supports the decision.

### B. The 15 hardest questions the engineers could ask

Focus on questions that expose weaknesses.

Include questions such as:

- Why not keep the monolith and scale it vertically?
- Why not migrate everything to microservices?
- How do you prevent double bookings?
- What happens if the practice system times out after processing a booking?
- What happens when the queue is full?
- How can you guarantee a booking confirmation within 60 seconds?
- How do you handle 6,000 requests/sec without overloading external vendors?
- How do you maintain a single source of truth during migration?
- What happens if a rollback occurs with bookings in flight?
- How do you prove that the architecture fits the €70k budget?
- How do you operate this system without an SRE team?
- Why should the company terminate its colocation contract?
- How do you guarantee that no medical information enters telemetry?
- How do you know that your cache is not serving dangerously stale slots?
- What would you simplify if the team could not deliver the proposed design?

For every question, provide:
- A concise answer.
- A deeper technical explanation.
- The trade-off.
- A likely follow-up question.

### C. Live scenario change

Simulate at least five changes the interviewers could introduce:

1. One practice-system vendor becomes unavailable for 30 minutes.
2. Seasonal traffic increases beyond 6,000 requests/sec.
3. The insurer moves its launch forward by three months.
4. The 99% confirmation-within-60-seconds requirement becomes 99.9%.
5. The company cannot terminate the data-centre contract at month 24.

For each, explain what changes, what remains unchanged, and which decisions need revisiting.

This preparation is for my personal use, not an additional formal deliverable.

---

## 14. AI workflow documentation — Mandatory

The company explicitly evaluates how AI was used.

Create a genuine record of your work as you proceed.

Do not fabricate conversations, tool usage, review results, timestamps, or decisions.

The AI workflow document must be at most one page.

It must include:

### Tools and setup
- Which agent/model was used.
- Which harness and tools were used.
- How the PDF was provided.
- Any reusable prompts, skills, instructions, or agents.
- What each tool was responsible for.

### Three to five important workflow steps
Describe the actual sequence of work.

For example:
1. Requirements extraction.
2. Initial architecture generation.
3. Quantitative validation.
4. Independent architecture challenge.
5. Final document refinement.

Reference the actual session log.

### How the output was checked
Document actual verification.

Examples:
- Recalculating booking throughput.
- Checking all constraints against the PDF.
- Challenging vendor rate-limit assumptions.
- Reviewing consistency and failure scenarios.
- Having a separate agent attack the design.
- Checking the final documents against the length limits.

### One place where AI was overridden
Identify a real instance where:
- AI proposed something.
- The proposal was incorrect, impractical, or insufficiently justified.
- The issue was identified.
- The final decision was different.

Do not invent an override merely to satisfy the requirement.

If no meaningful override occurred, conduct an additional genuine review and document an actual issue found.

### Time split
Record the actual time spent on:
- AI steering and drafting.
- Independent technical reasoning.
- Validation and review.
- Final editing.

Keep the total within the original three-hour limit.

Include a trimmed, genuine session log as an attachment.

Preserve the original interactions or tool traces. Do not manufacture a polished conversation and present it as a real log.

---

## 15. Final deliverable structure

Create a clean repository or output directory with this structure:

careconnect-case-study/
│
├── README.md
│
├── architecture/
│   ├── A1-TARGET-ARCHITECTURE.md
│   └── architecture-diagram.mmd
│
├── migration/
│   └── A2-MIGRATION-PLAN.md
│
├── decisions/
│   └── A3-ADR-1.md
│
├── AI-WORKFLOW.md
│
├── ai-evidence/
│   ├── session-log.md
│   └── prompts-and-agent-setup.md
│
└── interview-preparation/
    └── INTERVIEW-PREP.md

Adjust the format if a single PDF or another format produces a better submission, but preserve the separation of the four deliverables.

### README requirements

The README must:
- Explain where each deliverable is located.
- Summarise the main assumptions.
- State the architecture's core principles.
- State the total time spent.
- Explain what would have been done next if the three-hour limit had not applied.

Do not put my name in any filename.

---

## 16. Final quality gates

Before considering the assignment complete, verify the following.

### Functional and architectural correctness

- [ ] The architecture addresses 4,000 peak edge requests/sec.
- [ ] The architecture addresses 6,000 seasonal requests/sec.
- [ ] It handles 30 bookings/sec.
- [ ] External vendor rate limits are respected.
- [ ] Booking confirmation semantics are correct.
- [ ] Idempotency and duplicate prevention are addressed.
- [ ] Timeout and uncertain outcomes are addressed.
- [ ] Service data ownership is explicit.
- [ ] Booking no longer requires direct monolith database access.
- [ ] Patient and practice data migration is explained.
- [ ] Audit logging is addressed.
- [ ] Medical content is excluded from telemetry.
- [ ] EU data residency is preserved.

### Migration

- [ ] The month-9 architecture is explicit.
- [ ] The month-18 architecture is explicit.
- [ ] The month-24 colocation decision is addressed.
- [ ] The Strangler Fig strategy is explained.
- [ ] The source of truth during migration is explicit.
- [ ] Dual writes are avoided.
- [ ] A concrete Monday rollback is described.
- [ ] In-flight bookings and reconciliation are considered.

### Operational feasibility

- [ ] The architecture is achievable by 11 engineers.
- [ ] Operational complexity is justified.
- [ ] Availability and confirmation targets are addressed.
- [ ] Cost fits the €70k budget as a credible architectural target.
- [ ] Monitoring and failure detection are defined.

### Submission compliance

- [ ] One architecture diagram.
- [ ] A1 within 1.5 pages of notes.
- [ ] A2 within 1.5 pages.
- [ ] A3 within one page.
- [ ] A4 within one page, plus evidence.
- [ ] README included.
- [ ] No unnecessary deliverables included in the formal submission.
- [ ] AI workflow is genuine and reproducible.
- [ ] Total working time does not exceed three hours.

If any requirement cannot be demonstrated, explicitly identify the gap rather than pretending it has been solved.

---

## 17. How to work

Work autonomously, but do not confuse autonomy with making unverified decisions.

Follow this sequence:

1. Read and extract the full case study.
2. Build the constraints matrix.
3. Perform the quantitative calculations.
4. Propose the target architecture.
5. Challenge and refine the architecture.
6. Produce the diagram.
7. Write the migration strategy.
8. Write the ADR.
9. Validate all deliverables against the source.
10. Produce the AI workflow documentation.
11. Prepare the interview material.
12. Run the final quality gates.

Use separate subagents for independent reviews where the harness supports them. Assign them distinct roles and avoid having multiple agents simply agree with the same initial proposal.

Keep a record of material disagreements and how they were resolved.

**Important final instruction:**

I want a pragmatic architecture that I can personally defend in an interview.

Do not optimise for impressive terminology, maximum abstraction, or the largest possible number of services.

Prefer a well-reasoned modular and distributed architecture over unnecessary complexity.

Every important decision should answer three questions:

1. Why is this necessary for CareConnect?
2. What alternative did we reject, and why?
3. What is the cost or downside of our decision?

The final result should read like the work of an experienced architect who understands both distributed systems and the realities of delivering software with a small engineering team.