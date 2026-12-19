# A1. Target architecture and data ownership (month 18)

Diagram: [`architecture-diagram.mmd`](architecture-diagram.mmd).

## Numbers that shape the design (calculated)

- Searches at peak: 30 bookings/s × 100 ≈ 3,000/s, three quarters of the 4,000 req/s edge load; 1.2/s per practice on average.
- A 5 calls/s limit allows 0.8–1.7 bookings/s per practice; average peak-window demand is about 0.005/s.
- One booking on the slowest vendor: 7.5–15 s at the 2.5 s p95.

On average bookings sit far below vendor limits; a campaign at one practice may not. Searches never would, so they never reach a vendor.

## Synchronous and asynchronous

- **Synchronous:** slot search (a cache read), the booking request and its practice-system calls. "Confirmed" is shown only after the practice system confirms.
- **Asynchronous, on the event bus:** slot-cache updates, Booking's copy of patient and practice data, audit, notifications.
- Services publish through an outbox in the change's transaction: no dual writes.

## Booking flow at peak

1. **Search.** Availability answers from the slot cache, filled by polling and our booking events.
2. **Request** with an idempotency key; a repeat returns the existing booking.
3. **Claim.** Booking stores the booking and a unique claim on practice + slot, held until a final state. A second patient on that slot is refused.
4. **Practice system.** Each of the 3–6 calls is recorded before sending, so a crash leaves a known position.
5. **Bounded wait** (proposed 10 s): confirmed or rejected. The slowest vendor exceeds it by design.
6. **Pending.** The app polls; a notification follows.
7. **Unknown.** A timed-out call is `unknown`, never `failed`, and a create is never re-sent blindly. The reconciler reads the appointment back (matched on patient + slot) repeatedly over a set window before failing the booking. An appointment that appears later is cancelled. Unresolved cases go to a person.

A change is "book new, then cancel old"; the owed cancel is stored and retried.

**Cost:** two extra states for clients, a reconciler to run, and a slot blocked while an outcome is unknown.

## Slow, rate-limited practice systems

- **Per-practice call budget:** create, read-back, cancel, then slot refresh with a small reserved share.
- **Admission control.** At six calls per booking, about 37 bookings per practice can wait and still finish in 60 s ((60 − 15) × 0.83). Beyond that a booking queues as pending and spends the 99%-in-60-s allowance (1%, about 29,000 bookings a month), not downtime; one claim per slot keeps the queue finite. Past 10 minutes (proposed): "busy, try again".
- **One worker pool per vendor**, with timeouts and a circuit breaker. In an outage (the Sunday overrun) that vendor's practices show "temporarily unavailable"; others are unaffected.
- **4,000 and 6,000 req/s** are cache reads on stateless instances. A campaign gives no warning, so the search tier holds campaign capacity on weekdays 07:00–18:00 and scales down at night.
- **What breaks first:** slot freshness. Practice-desk appointments appear only at the next poll: one a minute per practice (proposed) is about 42 calls/s overall, 1/300 of a limited practice's budget at one call per refresh. A stale slot is rejected by the practice system, never double-booked.

## Ownership: who alone writes what

- **Directory (new):** patient accounts, patient–practice registrations, practice configuration, each practice's routing flag.
- **Onboarding:** registration requests and their status; once approved, Directory writes the registration.
- **Booking:** bookings and their steps, slot claims, idempotency keys; a read-only copy of the patient and practice fields it needs.
- **Availability:** the slot cache, derived. Its refresh calls Directory for practice configuration; no stored copy.
- **Audit writer:** the audit store.
- **Practice system:** the appointment; authoritative.

**Data read from the monolith today** moves to Directory, its only writer (ADR-1). Booking's copy, updated from Directory events, lags by seconds and survives a Directory outage.

**Access log.** Each read or change of patient data writes an audit event (who, action, time, record ID) in the same transaction; if that fails, the read fails. Events are numbered per service and checked for gaps. The Audit writer stores them in write-once EU storage for five years, apart from application logs and traces.

**Medical content.** The appointment reason lives only in an encrypted Booking field and the practice-system call; it is excluded from events, dead-letter entries and the monolith feed, and request bodies are not logged.

## Running it

Production access is a personal, expiring, audited grant. Alerts: booking success, confirmation time, vendor errors, stale-slot rejections, oldest unknown booking, audit gaps.

**Budget:** not proven; see A2.
