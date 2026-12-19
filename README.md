# CareConnect case study, Track A

## Where each part is

| Deliverable | File |
|---|---|
| A1 Target architecture and data ownership | [`architecture/A1-TARGET-ARCHITECTURE.md`](architecture/A1-TARGET-ARCHITECTURE.md), diagram in [`architecture-diagram.mmd`](architecture/architecture-diagram.mmd) (rendered: [`architecture-diagram.png`](architecture/architecture-diagram.png)) |
| A2 Migration path | [`migration/A2-MIGRATION-PLAN.md`](migration/A2-MIGRATION-PLAN.md) |
| A3 Decision record | [`decisions/A3-ADR-1.md`](decisions/A3-ADR-1.md) |
| A4 AI workflow | [`AI-WORKFLOW.md`](AI-WORKFLOW.md), attachments in [`ai-evidence/`](ai-evidence/) |

## Core principles

1. The practice system is authoritative for every appointment. CareConnect never says "confirmed" before it does.
2. Slot availability is indicative. Searches never call a vendor.
3. One writer per piece of data; no service reads another's database; no dual writes.
4. One owner per practice during migration.
5. A timed-out booking is unknown, not failed, and is resolved by reading back, never by re-sending.
6. Few parts, managed where possible, sized for eleven engineers.

## Assumptions (the scenario does not say)

- Vendors offer no idempotency keys and no slot holds, but an appointment can be read back and matched on patient + slot.
- No vendor pushes slot changes; slots are polled.
- Any practice may be on a rate-limited vendor, so every practice has a call budget.
- The insurer's app reaches us server-to-server through a partner API with its own quota. It is a facade at the edge: for practices not yet moved it calls the monolith endpoints our apps use today.
- A paged weekday rota covering 07:00–18:00 replaces today's best-effort on-call.
- One EU region over three zones is an accepted risk; backups and the audit store are copied to a second EU region under a separate account.
- "Busy, try again", an open circuit breaker and the rollback pause count against the 99.9%. A booking queued past 60 s counts against the 99%-in-60-seconds target instead.
- A flu campaign's bookings concentrate on the inviting practice.
- A month is about 2.9 million bookings (4.3 Mondays × 200,000 plus 17.4 other weekdays × 120,000, weekends ignored), so the 1% allowed to confirm late is about 29,000.
- Patient logins move as stored credential hashes; nobody resets a password or re-registers.
- The monolith's database can publish its changes (log capture or a replica) without adding Monday load.
- Feeds into the monolith (bookings; Directory changes for four weeks after the writer switch) go through a monolith import endpoint, not into its tables.
- The monolith's nightly practice-data batch stops for a practice when it moves; adapter polling replaces it.
- The colocation notice period is six months or less; if longer, the decision moves to the month-15 load test.
- The CDN and WAF process traffic only in the EU and cache no patient responses; notifications carry no patient or medical content.
- Numbers marked "proposed" (10 s wait, one-minute poll, 10-minute queue, four-week feeds, wave sizes, alert thresholds) are starting values to tune, not measured.

## Open questions we would put to the company

- How practices divide across the six vendors, for existing and insurer practices. It sets the adapter order and the month-9 state.
- How often each vendor lets us poll, and how many calls a refresh takes. It sets slot freshness.
- The booking rate during a 6,000 req/s campaign.
- From when the €70,000 budget applies. The scenario gives it only "at target load"; A2 treats it as the ceiling throughout.
- Whether the €25,000 data-centre cost can be reduced before month 24 once the monolith carries no traffic. A2 treats it as fixed.
- Whether a vendor's own outage counts against the 99.9%.
- Whether every vendor rejects a booking for a slot that is already taken. "Never double-booked" in A1 relies on it.
- Whether the insurer's calls carry the member's identity (needed for the access log's "who") and whether the insurer keeps the appointment reason.
- How the new platform authenticates patients today, and where credentials live.
- What the nightly batch syncs, and how the monolith reads slots.
- Whether the insurer launch can start with practices already on the new platform (the month-9 fallback in A2).

## Not proven

- **Budget.** That the cloud fits €45,000 a month while the data centre still costs €25,000: about 18 times today's cloud bookings (120,000 a weekday against about 6,750) on 2.25 times the money. It needs the month 7–8 and month 15 load tests with cost measured.
- That month-18 cost is the peak: audit storage grows for five years, and the search tier holds campaign capacity all weekday.
- That four vendor adapters fit before month 9; two took two years.
- That over 60% of edge traffic is on the new platform by month 9: about 2,000 req/s then, and the monolith carries about 765 today (85% of 900, assuming traffic follows the booking share), which already slows it.

## Deliberately left out

Service catalogue, second decision record, cost model, technologies to avoid, cloud brand, front ends, team organisation (beyond the on-call assumption), disaster-recovery targets in numbers, data-centre decommissioning steps.

## Time spent

See the time split in `AI-WORKFLOW.md`.

## What we would do next with more time

- Get the vendor split and redo the month-9 plan with real counts.
- Work one poll-interval calculation per vendor and set the maximum cache age.
- Define the change and cancel flows step by step, including a patient with two open requests.
- Put numbers on recovery time and recovery point.
