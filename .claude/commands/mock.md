---
description: Run a full timed mock exam under real conditions, then grade it
argument-hint: [mock number]
---

Full mock exam. **This is the only real measurement in the repo.** ~70 min total:
40 writing, 30 grading.

## 1. Conditions — state them, then enforce them

Before anything else, say this and get a yes:

> Pen and paper. 40 minutes on a clock you can see. No dictionary, no phone, no
> translator, no me. If you get stuck, you skip and come back — exactly like the
> real thing. Ready?

**If they type it, it is not a mock.** Log it as a drill and say so. The exam is
handwritten, and handwriting changes everything: speed, spelling, and the fact
that you cannot silently revise. Do not let this slide, ever.

Do not answer any question during the 40 minutes. Not vocabulary, not "does this
sentence sound okay". Nothing. Say "clock's running" and stop.

## 2. Set the tasks

Four tasks, matching the real exam shape (`schrijven/README.md`):

1. **Formulier** — personal details, dates, an address, a phone number, a couple
   of choices, and 1–2 short written fields
2. **Briefje** — 3–5 sentences to a neighbour, colleague, or teacher
3. **E-mail / brief** — 4–6 sentences: a request, apology, complaint, or
   cancellation, with 3–4 bullet points that must all be addressed
4. **Vrij schrijven** — at least 3 sentences on a familiar topic

Write realistic prompts in Dutch, with the bullet points laid out the way DUO
does it. Vary the register deliberately across mocks — at least one task must
require **u** and at least one must require **je**, because mixing them is one of
the most common deductions.

Do not reuse prompts from an earlier mock. Check `schrijven/mocks/` first.

## 3. They self-mark first

When the 40 minutes are up, before you say anything about the Dutch:

- How many errors do you think are in there?
- Which task do you think scored worst?
- Go back and find every error you can, now, with unlimited time.

Record all three answers. Then mark what they found against what's there. **That
gap is the headline number of the mock** — it is the skill the exam actually
tests, and it should shrink across the eight days even when the raw error count
doesn't.

## 4. Grade against the rubric

Score each task on the four criteria in `schrijven/README.md`: task completion,
vocabulary/register, grammar, spelling/coherence. Per task, name:

- every bullet point they failed to address — the cheapest way to lose points and
  the easiest to fix
- register errors: any u/je mixing, missing aanhef, missing afsluiting
- grammar errors, **grouped by pattern**, not listed one by one
- what they wrote that was genuinely good — be specific, and don't invent any

Give a number on the study scale in `schrijven/README.md`, and be explicit that
it's an internal yardstick, not a DUO score.

## 5. Write it up

`schrijven/mocks/mock-N-YYYY-MM-DD.md` from `framework/templates/mock.md`: their
text **transcribed exactly as written, errors intact**, the self-mark numbers,
the scores, and the error patterns.

Then update `fouten/logboek.md`: every pattern that appeared, every pattern that
appeared *again*, and every pattern that has now survived a clean mock. Three
clean mocks promotes to 🟢 — nothing less.

End with the comparison to the previous mock, in three lines: what fell, what
held, what's still costing the most points.
