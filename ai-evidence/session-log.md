# Session log (trimmed)

The drafting session (§1–§11; a later audit session is §12), 17 December 2026, 09:28 to 11:17 (UTC−03:00). This file was put together by the agent from the session itself: questions, options and my answers are copied as they appeared; long tool output and reviewer reports are cut down to their headlines. Nothing was added. The untrimmed chat can be exported on request.

## §1 Start (09:28)

**Me:** "Follow the instructions in the Architect Prompt Challenge to solve the Track A for the case study. Create a repo on my github to submit the derivables. Don't make assumptions and check with me before making any decisions."

**Agent:** read the brief and the 10-page PDF, then asked four set-up questions.

| Question | My answer |
|---|---|
| How should the GitHub repository be created? | Local folder only for now |
| How often should I stop and check decisions with you? | Two checkpoints |
| Where should the interview-prep document go? | Outside the repo |
| How should the override and time split be recorded? | From this chat plus your figures |

## §2 Numbers before design

Agent's message (shortened): 70,000 bookings / 5,400 s ≈ 13 bookings/s on average against 30 in the busiest minute; 30 × 100 ≈ 3,000 searches/s; 90–180 vendor calls/s for bookings; 0.8–1.7 bookings/s per practice under a 5 calls/s limit; 1.2 searches/s per practice, so "the rate limit bites on reads, not on bookings"; 7.5–15 s per booking at the slow vendor's p95; about 14 minutes a month of allowed downtime; cloud budget €45k if the data centre still costs €25k. It also listed five things the scenario does not say.

## §3 Checkpoint 1: architecture

| Question | Options offered | My answer |
|---|---|---|
| How should a booking be confirmed to the patient? | Bounded wait, then pending / Synchronous end to end / Always asynchronous | Bounded wait, then pending |
| Which services should own patient and practice data? | One Directory service / Separate Patient and Practice / Grow existing services | One Directory service |
| How should Booking get that data? | Local read copy via events / Call the owner's API | Local read copy via events |
| How should slot searches be served within vendor limits? | Pre-filled slot cache / Read-through cache | Pre-filled slot cache |
| Which assumptions do you accept? | No vendor idempotency or holds / Polling only / Any practice may be limited / Insurer uses a partner API | All four |
| What to do when a call times out? | Mark unknown, read back / Fail and release | Mark unknown, read back |
| Where is the access log written? | Events to append-only store / Synchronous audit API / Each service's own table | Events to append-only store |
| How to stop two people booking one slot? | Short hold in our store / Let the practice system decide | Short hold in our store |

## §4 Checkpoint 2: migration and decision record

| Question | Options offered | My answer |
|---|---|---|
| What decides which system owns a booking? | One owner per practice / Percentage of traffic / By capability | One owner per practice |
| How should patient and practice data move? | Copy first, switch writer once / Switch writer before month 9 / Leave it in the monolith | Copy first, switch writer once |
| How does the monolith know new-path bookings for rollback? | One-way feed to the monolith / Rebuild at rollback time | One-way feed to the monolith |
| Data centre at month 18, contract at 24? | No traffic at 18, end at 24 / Keep some functions, renew / Decide at month 18 | No traffic at 18, end at 24 |
| Which decision should ADR-1 cover? | Data ownership move / Booking consistency model / Per-practice routing | Data ownership move |

The agent then wrote first drafts: A1 1,147 words, A2 1,034, A3 584.

## §5 Three independent reviews (headlines as reported)

**Distributed systems:** (1) a negative read-back is treated as final; (2) the claim is "expiring" but pending/unknown have no time bound; (3) bookings already in a practice's other system are not handled; (4) "each path refuses a practice it does not own" has no stated flag source; (5) the 3–6 calls are not atomic and steps are not journalled; (6) change and cancel are under-specified; (7) the call budget ignores non-booking calls; (8) deliberate refusals are not counted against the contract. Numbers: all PDF figures quoted correctly and calculations recomputed as correct; unsupported: "already slows at 900 req/s", "about 37", "one to two minutes", renewal fallback omits the three-year term.

**Principal architect:** (1) all three documents break the length caps; (2) the month-9 state is asserted, not shown; (3) "the monolith reads and writes through Directory's API" is not feasible for this team; (4) 99.9% and the rollback assume people the scenario does not have; (5) phase 1 is overloaded; (6) slot freshness and the 60-second target are unquantified; (7) budget logic is circular; (8) the diagram and ownership list disagree with the text.

**Security and reliability:** (1) 99.9% has nobody behind it; (2) rollback does not cover most of the target load; (3) the audit trail is tamperable and can lose events; (4) appointment reason has unguarded leak paths; (5) Sunday maintenance overrun is under-specified; (6) no disaster-recovery position; (7) EU residency at the edge is asserted, not shown; (8) production access gets one sentence.

## §6 Triage: four findings put back to me

| Question | Options offered | My answer |
|---|---|---|
| What replaces "the monolith uses Directory's API after the switch"? | Switch after screens move / Switch early, feed back one-way / Keep my original plan | Switch after screens move |
| A moved practice's existing future bookings? | Move open bookings with the flag / Route by booking | Move open bookings with the flag |
| What should the plan commit to at month 9? | Adapters by need, named fallback / All six adapters by month 7 / Ask the company first | Adapters by need, named fallback |
| Which operations assumptions do you accept? | Paged cover 07:00–18:00 / Single region, second-region backups / Refusals count as downtime / EU-only edge and plain notifications | All four |

Fixed in the text without a question, as consequences of choices already made: claim held until a final state; repeated read-back before failing; each vendor call recorded before sending; call-budget priority order; derivation of "about 37"; audit event numbering and gap check; appointment reason excluded from events, dead-letter entries and the monolith feed; versioned routing flag; rollback limits stated; colocation fallback reworded.

Left as open questions or "not proven" in the README: poll interval, vendor split, campaign booking rate, cost fit, adapter timeline, recovery targets.

## §7 Length and consistency

Second drafts: A1 1,022, A2 922, A3 575. After cutting: A1 825, A2 818, A3 525 (`wc -w`, which also counts Markdown symbols). The diagram was rendered, simplified once (one outbox edge per service; notification sender added; refresh results routed through Availability) and rendered again.

## §8 My review of the first delivery (10:20)

**Me:** "A few things I like to flag before diving too deep. The architecture diagram is hard to read, organize the building blocks in a simpler and readable way. The budget limit is important, let's work around that to have evidence or proof that we are on budget, which is the most important part of a plan. Ask the re-reviewers to look for it. Stick to the page sizes for the result, that's a hard limit on the derivables"

| Question | Options offered | My answer |
|---|---|---|
| What kind of budget evidence do you want, given the pack excludes a cost model? | Short priced budget check / Scenario arithmetic and gates only / Full cost model as attachment | "one liners are okay, it's important just to flag it" |
| Where should the budget evidence live? | Inside A2, within its cap / In the README / Split | Inside A2, within its cap |

The agent redrew the diagram in layers (rendered four times), added "Budget by phase" to A2 and cut the documents to A1 748, A2 748, A3 500 words (`wc -w`).

## §9 Second review round (headlines as reported)

**Budget and feasibility:** (1) budget flag understates the gap; (2) the €70k is applied from month 0 without saying so; (3) "if over" levers contradict the design; (4) costs that grow after month 18 are unflagged; (5) colocation criterion is ambiguous; (6) month-9 gate misses insurer members at monolith-routed practices; (7) diagram is readable but not self-explanatory.

**Correctness and security:** (1) registration in months 9–16 is undefined; (2) rollback steps 2 and 3 contradict; (3) "pauses about as long as the bounded wait" is unsupported; (4) auto-drain misfires on a vendor outage; (5) medical content: "exists only in…" is false; (6) budget: the scale of the ask is not flagged; (7) audit gaps. Both confirmed the word caps and the arithmetic.

| Question | Options offered | My answer |
|---|---|---|
| How are new registrations written between month 9 and the writer switch? | Through one monolith endpoint / Move patient accounts early / Flag it only | Through one monolith endpoint |

All other findings were fixed as word-for-word swaps inside the caps, or added to the README's open questions and "not proven" list (when the €70k applies, whether the €25k can fall before month 24, vendors rejecting taken slots, insurer identity and retention, audit storage growth). Final counts: A1 748, A2 749, A3 500.

## §10 My questions on the result (10:55–11:09)

I asked why Directory is needed, what the notification sender is, how vendors and adapters differ, and what a "wave" is. Outcomes: a one-line definition of "wave" added to A2; the agent admitted A1 did not say how Availability gets practice configuration. I said: "I don't like copies of data, can availability call the directory if needed?" The agent offered three options; I chose "Availability calls Directory; Booking keeps its copy". A1 and the diagram were updated. Final counts: A1 750, A2 750, A3 500, A4 494.

## §11 Kinds of service (11:14–11:17)

I asked whether naming the type of service for each key part would add value. The agent proposed kinds of service with AWS names as examples only, to go on the diagram labels because the written deliverables are at their caps. I agreed. Diagram updated; no word counts changed.

## §12 Second session: audit against the brief (19 December)

A new agent session two days later (Claude, model Fable 5.2, in the Claude desktop app, working in this folder). It had not seen the drafting session. Put together by that agent in the same way as the sections above; my messages are copied as written.

**Me:** "Based on the Track A study for software architect. Verify if all the derivables are present in the careconnect-case-study folder and addressed as the document stated. Verify if the assumptions, the plan, the decisions make sense. Flag potential gaps and if the architecture is flexible."

**Agent** (headlines): all four deliverables and the README present, every bullet of the brief answered, every calculation recomputed and correct. Compliance: A1 at 754 words against a logged 750; two renders of the diagram, one unreferenced; time split unfinished and session end time inconsistent with this log; this log is a summary, not a raw export; the folder is not yet a repository or zip. Design gaps: (1) the vendor limit does bite on bookings during a campaign at one practice; (2) the month-9 gate accepts a monolith load that already slows it; (3) only practices move, never capabilities, so there is no lever if adapters slip; (4) the writer switch has no rollback; (5) login is not mentioned; (6) slot freshness has no number; (7) diagram: no arrow from Availability to Directory, none for approved registrations, data-centre link drawn as an event; (8) nothing replaces the nightly batch, and the partner API needs a route to the monolith. Three unstated assumptions: change capture from the monolith's database, how the monolith ingests the booking feed, the colocation notice period.

**Me:** "Apply compliance fixes"

A1 trimmed to 749 words; the session end time corrected to 11:17 here and in AI-WORKFLOW. Left for me: my own review time, the raw chat export, which diagram render to keep, the override example, the repository or zip.

**Me:** "What about the gaps you mentioned first? Suggest way to address them"

The agent proposed one fix per gap, each as a swap inside the word caps or a README line.

**Me:** "Draft all fixes"

| Gap | Change |
|---|---|
| 1 Campaign bookings | A1: "on average"; beyond the 60 s queue a booking stays pending and spends the 99%-in-60-s allowance; refusal only past a proposed 10 minutes |
| 2 Month-9 gate | A2: the monolith must meet the contract targets at projected month-9 load; over 60% of edge traffic on the new platform; fallback of launching at moved practices only |
| 3 Capability fallback | A2: each adapter reads slots first, so search can leave the monolith before booking |
| 4 Writer-switch rollback | A2 and ADR-1: midweek switch, four-week feed back to the monolith |
| 5 Login | README assumption and open question |
| 6 Slot freshness | A1: one poll a minute per practice, about 42 calls/s overall; stale-slot rejections added to the alerts |
| 7 Diagram | Two arrows added; data-centre link drawn thick; Onboarding ownership line in A1 extended |
| 8 Batch, partner API, unstated assumptions | README assumptions, open questions and "not proven" |

Paid for inside the caps by cutting repeated lines (the 14-minute figure and the region sentence in A1, the patient-data writer bullet in A2). The agent changed the diagram source and, with no Mermaid renderer on this machine, re-rendered `architecture-diagram.png` in headless Edge after I approved each command. Final counts: A1 749, A2 750, A3 500, A4 498.