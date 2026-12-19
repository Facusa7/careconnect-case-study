# ADR-1: Patient and practice data move to a Directory service that is their only writer

**Status:** proposed

**Context:**
- Booking reads patient and practice data straight from the monolith's database over a private link. Every new-platform booking depends on that link, the data centre and a 12-year-old schema.
- The insurer contract sets 99.9% monthly availability for booking on weekdays 07:00–18:00: about 14 minutes a month.
- The colocation contract ends in 24 months and the data centre is about €25,000 of a €70,000 monthly budget.
- Patients must not be asked to re-register, and their accounts are shared across practices, so this data cannot move practice by practice.

**Decision:** One Directory service owns patient accounts, registrations and practice configuration, in separate schemas of one database, and becomes their only writer. No service reads another service's database. Booking keeps a read-only copy of the fields it needs, updated from Directory's events. Before month 9, Directory is a read-only copy fed one-way from the monolith's database. Once the monolith's patient and practice screens have moved (months 12–16), Directory becomes the writer in one midweek night.

**Alternatives considered:**
- *Keep the monolith's database as the system of record, with a read replica in the cloud.* Lost: the data centre stays in booking's data supply and in the budget, the contract cannot be ended, and every service stays tied to the legacy schema.
- *Separate Patient and Practice services.* Lost: two more services for this team, and nothing in the scenario shows they must scale or change apart. Separate schemas keep the split open.
- *Booking calls Directory on every booking instead of keeping a copy.* Lost: Directory would spend part of booking's 14 minutes a month.
- *Switch the writer early and point the monolith at Directory's API.* Lost: rewiring the monolith is close to a rewrite for eleven engineers.

**Consequences:**
- *Easier:* booking works without the private link or the data centre; the colocation contract can end; one answer to who owns a field.
- *Harder:* Booking's copy lags by seconds, so a new patient may not be bookable for a moment. The monolith's database stays the system of record, and in the registration path, until month 16. For four weeks after the switch a feed keeps the monolith current; later, going back needs a reverse data migration.
- *To run:* one more service and database, the one-way replication, a four-week feed back, the event feed, a comparison job.

**How we will know it was wrong:**
- Before the switch: the comparison between the monolith's data and Directory does not reach two weeks of zero differences. Then we do not switch.
- After the switch: Booking's copy lags more than 30 s (proposed) during a Monday peak, or more than 0.1% of failed bookings trace to missing or stale Directory data.
- Over time: Directory and Booking need a joint release more than once a month.
- We look before the switch, four Mondays after it, and at month 18.
