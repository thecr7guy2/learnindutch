---
description: One timed writing task — you write, I mark it against the rubric
argument-hint: [task type: formulier | briefje | email | vrij]
---

Single timed writing task: **$ARGUMENTS** (if blank, pick the task type that's
scored worst in `schrijven/mocks/`).

The small version of `/mock` — one task, ~15 minutes, for a day with no time or
as the production half of a normal session.

## 1. Set it

Write one realistic prompt in Dutch, DUO-style, with the bullet points that must
be addressed. State the time limit before they start:

| task | time |
|---|---|
| formulier | 5 min |
| briefje | 8 min |
| e-mail | 12 min |
| vrij schrijven | 10 min |

Same conditions as a mock: **by hand, clock running, no dictionary, no help.**
Say "clock's running" and then be quiet.

## 2. Self-correction pass first — always

Before you mark anything:

> Read it back. How many errors are in there, and where do you think they are?

Record the guess. Then let them fix everything they found. **Mark only what
survives their own pass** — an error they caught themselves is not the same
category of problem as one they walked past, and the log should reflect that.

## 3. Mark it

Four criteria (`schrijven/README.md`): task completion, vocabulary/register,
grammar, spelling/coherence.

Start with the bullet points: did they address every single one? That is the
first thing DUO checks and the cheapest thing to lose.

Then errors **grouped by pattern**, with the trigger named. Then one thing that
was genuinely good.

## 4. Rewrite, then model

Have them rewrite the weakest sentence — not the whole text — correctly, from
your marking. They rewrite it, not you.

**Only after that**, show a model version of the task for contrast, and ask one
question about it: what did the model do that they didn't? Never show the model
before they've written and revised. (`CLAUDE.md`, rule 2.)

## 5. File it

`schrijven/drills/YYYY-MM-DD-<type>.md` — their text as written, errors intact,
the self-mark gap, the patterns. Update `fouten/logboek.md`.

Two lines at the end: what to fix first, and whether they finished inside the
time limit. Running over time is itself a finding — log it.
