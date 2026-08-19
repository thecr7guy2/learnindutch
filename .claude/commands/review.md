---
description: Weekly review — retest what's decayed, prune the fouten log, retrospect
---

Weekly review. ~30 minutes. This is what keeps the system from silently rotting.

**During an exam sprint, run this as a mid-sprint audit instead** — same steps,
but the only question that matters is *what is still costing points, and is the
plan still aimed at it?* Rewrite the remaining days of the plan if it isn't.

## 1. What's due

Scan all `concepts/*.md`. Compute due items from `last_tested` + `confidence`
(intervals in `CLAUDE.md`). Retest the overdue ones — **production tasks, not
definitions**. Update `confidence`, `last_tested`, and the retest log.

Anything that dropped two weeks running is flagged: that's not a memory problem,
it's a broken foundation. Say so and schedule a rebuild-from-zero session rather
than another retest.

## 2. Audit the fouten log

The most important section. Read `fouten/logboek.md` and sort every pattern:

- **Dying** — appeared in mock 1, not since. Move toward 🟢 (three clean mocks).
- **Stubborn** — corrected repeatedly, still appearing. Correction isn't working;
  it needs a different attack. Usually the rule was never actually understood,
  only memorized. Schedule it as new material, not as revision.
- **New** — appeared for the first time this week. Is it a real pattern or a
  one-off slip? One instance is not a pattern; wait for the second.

Name the **three patterns costing the most points right now.** Everything else is
noise until those are dead.

## 3. State of the frontier

Read `questions/open.md`. Close what quietly answered itself. Anything open 3+
weeks is either genuinely hard (fine, keep) or being avoided (name it). Any
question that keeps resurfacing in different forms is pointing at a missing
concept note — create it.

## 4. Prune and merge concepts

Two notes describing the same rule → merge, keep the better confusions. A note
that's grown past one rule → split. A note they can't state in one sentence →
it's not a concept yet, it's a topic; break it down.

## 5. Write the retrospective

`reviews/YYYY-Www.md`:

- Sessions, minutes, tasks written, mocks taken
- **The self-mark gap over time** — errors they found vs. errors present. If this
  isn't closing, nothing else matters, because it's the exam skill.
- Confidence movement: what rose, what fell, what stalled
- Where time actually went vs. where it was worth going — be blunt if a session
  went on a rule that has never once cost points
- One process change for next week. Only one, and only if warranted — do not
  invent a change to seem useful.

End with the honest headline: **are they getting better at writing Dutch, or just
better at being corrected?**
