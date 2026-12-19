# A2. Migration path from the monolith

## Pattern: Strangler Fig at the edge, one practice at a time

The gateway sends each practice's booking traffic to the monolith or the new platform. A **wave** is a batch of practices moved together, and the unit of rollback. It fits: the team already moved 120 practices this way, each step is small with a way back, and the monolith cannot grow.

**Cost:** two systems to run and pay for until month 24, plus a feed back.

## Source of truth while both are live

- **The appointment:** the practice system.
- **Inside CareConnect:** each practice has one versioned routing flag (`old`, `draining`, `new`), written only by Directory.
- **Open bookings move with the flag**, so change and cancel go to the owner.
- **No dual writes.** For four weeks after a wave, new-platform bookings, changes and cancels are copied one-way to the monolith.

## Phase 1: months 0–9

- **0–1:** get the vendor split of practices; it sets the adapter order.
- **0–4:** booking reliability (the A1 flow) and the audit pipeline. Directory's patient and practice data is a **read-only copy** fed one-way from the monolith's database; Booking switches to its own copy once a comparison shows no differences. Practices on the two connected vendors move.
- **3–8:** missing adapters one at a time, most practices first. Partner API.
- **7–8:** load test with vendor simulators at 4,000 req/s, 30 bookings/s and a 6,000 req/s campaign; cloud cost measured.

**Live at month 9:** the insurer's new practices are onboarded only on the new platform, on vendors with a live adapter. All existing practices on the first two vendors have moved. Booking no longer reads the monolith's database. The monolith still writes patient and practice data; Onboarding registers new patients through one monolith endpoint.

**Gate:** at projected month-9 Monday load, the monolith meets the contract targets. That needs over 60% of edge traffic on the new platform (about 15% today). **If not:** insurer members first book only at moved practices.

**If an adapter is late:** its practices join later, never via the monolith. Each adapter reads slots first, so search can leave the monolith before booking.

## Phase 2: months 9–18

- **9–16:** remaining adapters, then remaining practices in weekly waves on a midweek evening. Sizes grow (proposed 10, 50, 100), capped by the monolith's capacity to take a wave back.
- **12–16:** practice administration and onboarding screens move to the new platform. **Then** Directory becomes the only writer, in one midweek night, after two weeks of zero differences. For four weeks its changes feed back to the monolith, so going back is a flag flip.
- **15:** load test and cost again.

**Live at month 18:** all 2,500 practices and all traffic on the new platform. The monolith is a read-only archive.

## Rolling back one step on a Monday

A wave of 50 practices moved on Wednesday. Monday 08:20, their bookings start failing.

1. **Detect and stop.** When a wave (tagged in metrics) does clearly worse than other practices on the same vendor, the alert sets it to `draining` and pages the engineer; new bookings get "try again in a minute".
2. **In-flight bookings** finish on the new platform. Those still `unknown` go to the monolith as occupied slots; only the new platform's reconciler resolves them, and the feed stays on until it has.
3. **Check:** nothing in progress except `unknown`, the monolith's copy is current, the monolith has capacity.
4. **Flip** to `old`. The monolith's copy becomes the owned record.
5. **Reconcile** the wave's bookings against the practice systems.

**Trade-off:** those practices' booking pauses for minutes, rather than two paths writing at once.

**Limits:** only practices moved in the last four weeks. Insurer practices can only roll back a release.

## Budget by phase

- **Flag:** the €70,000 is not proven; the scenario gives no prices.
- **Until month 24** the data centre costs €25,000, so the cloud ceiling is **€45,000**: about 18 times today's cloud bookings on 2.25 times the money. After it, €70,000.
- **Evidence:** cloud cost measured at target load in months 7–8 and 15.
- **If over:** lower search-capacity floor, slower polling or slower waves, each spending availability, freshness or schedule; the board hears after either measurement.

## Colocation contract

**End it at month 24.** That depends on evidence at month 18: Monday peaks and a campaign served cloud-only within contract targets, all data and audit logs moved and restorable, and cloud cost within €45,000.
