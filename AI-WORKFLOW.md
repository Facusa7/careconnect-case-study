# A4. AI workflow

## Tools and set-up

- **One drafting session:** Claude (model Fable 5.2) in the Claude app, with file tools, a Linux workspace and subagents. It read the PDF, did the arithmetic, drafted every document and rendered the diagram.
- **Steering prompt:** a reusable brief, [`ai-evidence/architect-prompt-challenge.md`](ai-evidence/architect-prompt-challenge.md), plus one instruction of mine: *"Don't make assumptions and check with me before making any decisions."*
- **Reviewer subagents** with separate roles, which had not seen the drafting and were told to attack, not edit. Prompts: [`ai-evidence/prompts-and-agent-setup.md`](ai-evidence/prompts-and-agent-setup.md).

## The steps that mattered (see [`ai-evidence/session-log.md`](ai-evidence/session-log.md))

1. **Numbers before design** (log §2). Figures extracted and calculated before any design. Result: the 5 calls/s limit bites on slot searches, not bookings.
2. **Decision checkpoints** (log §3–4). Twelve choices and four gaps were put to me as options with their cost. I chose; the agent drafted from my answers.
3. **Independent attack** (log §5–6). Three reviewers produced 24 findings; four changed the design and came back to me.
4. **My review** (log §8). I sent the work back: diagram too hard to read, budget not flagged clearly enough, length caps to be treated as hard limits.
5. **Second attack, on budget** (log §9). Two reviewers re-read the revised drafts; one more design gap came back to me.

## How the output was checked

- **Numbers:** reviewers recomputed every calculation against the PDF in both rounds. All matched; unsupported claims ("already slows at 900 req/s", "one to two minutes") were removed.
- **Budget:** a reviewer was told to attack it. It found the flag understated the gap, so A2 now says it plainly: about 18 times today's cloud bookings on 2.25 times the money. It remains unproven and flagged.
- **Design:** reviewers found real faults, among them a claim that expired before an unknown booking was resolved, and rollback steps that contradicted each other. Each was fixed or stated.
- **Length:** `wc -w` on every deliverable.
- **Diagram:** rendered and inspected.
- **Fresh audit** (log §12): a later session checked the folder against the PDF and found eight design gaps; I approved its fixes.

## One place the AI was overridden

The agent proposed that after the writer switch the monolith should use Directory's API for patient and practice data, at months 9–12, and I first accepted it. The architect reviewer pointed out that rewiring a 12-year-old monolith is close to a rewrite for eleven engineers. I rejected the proposal and chose to switch the writer only after the monolith's screens have moved (months 12–16). The cost, stated in ADR-1, is that the monolith's database stays the system of record longer.

## Time split

- Drafting session: 09:28 to 11:17, roughly 110 minutes, about half of it my reading and answering.
- **My own review of the final documents: 40 min of review in a different Claude Code session. Session log 12**
- Not given to AI: the choices. Every decision, assumption and accepted risk here was made by me from options; the agent was not allowed to decide.
