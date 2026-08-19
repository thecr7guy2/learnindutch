# Leren voor het inburgeringsexamen

Working through the DUO inburgeringsexamen (A2), one component at a time, with a
learning system built around one idea: **an exam is not passed by knowing more,
it's passed by making fewer of the same six mistakes under time pressure.**

So the centre of this repo is not notes. It's
[`fouten/logboek.md`](fouten/logboek.md) — a ranked list of the errors I actually
make, with the trigger that sets each one off.

> **How I'm learning this →** [framework/HOW-IT-WORKS.md](framework/HOW-IT-WORKS.md)
> The daily ritual, the commands, and why it's shaped that way.

---

## The five components

| exam | status | date | plan |
|---|---|---|---|
| **Lezen** (reading) | ✅ passed | — | — |
| **Schrijven** (writing) | 🟨 **active — 8 days** | **Thu 27 Aug 2026** | [schrijven/PLAN.md](schrijven/PLAN.md) |
| **Spreken** (speaking) | ⬜ not started | not booked | [spreken/](spreken/) |
| **Luisteren** (listening) | ⬜ not started | not booked | [luisteren/](luisteren/) |
| **KNM** (Dutch society) | ⬜ not started | not booked | [knm/](knm/) |

Reading is done. Everything in the repo is currently pointed at **Schrijven**.

## Schrijven — the one that's live

Thursday 27 August. **Pen and paper, 40 minutes, 4 tasks**: a form, a short note,
an email, and a free-writing task. Marked by humans on task completion,
vocabulary and register, grammar, and spelling.

Format and rubric: [`schrijven/README.md`](schrijven/README.md).
The 8-day plan: [`schrijven/PLAN.md`](schrijven/PLAN.md).
Phrases to memorize: [`schrijven/zinnen.md`](schrijven/zinnen.md).

**Kaartenbak** — the flashcard drill, for the bus and the ten spare minutes.
A single self-contained HTML file, no build step: open [`app/index.html`](app/index.html),
or `cd app && python3 -m http.server 8080` to use it on your phone.
Four decks (verbs, adjectives, pronouns, phrases), Leitner boxes, English
interface with Dutch content, and a **type mode** — because spelling is marked and recognising a
word is not the same as being able to write it. See [`app/README.md`](app/README.md).

```
day 1  MEASURE      cold mock, no prep — find out what's actually true
day 2  DIAGNOSE     mark it, build the error log, learn the rubric
day 3  PROCESS      formulier + briefje — the marks you lose by not reading
day 4  STRUCTURE    the email skeleton, u vs je, chunk bank
day 5  WORD ORDER   the single biggest grammar loss at A2
day 6  VERBS + MOCK 2
day 7  REPAIR       nothing new. only what's still bleeding points.
day 8  REHEARSE     dress rehearsal, checklist, logistics, stop
```

Days 1–2 buy the rest of the plan. Everything after is aimed by what they find.

## The commands

| command | what |
|---|---|
| `/start <topic>` | open a session — cold retrieval, then FRAME |
| `/checkpoint <what>` | capture a confusion or an error mid-flow, ~30 sec |
| `/wrap` | close it — unaided production, then the journal. **mandatory** |
| `/schrijf [type]` | one timed writing task, marked |
| `/mock [n]` | full 40-min exam under real conditions |
| `/explain <concept>` | test a grammar point — explain it, then produce it |
| `/review` | weekly retest, fouten audit, retrospective |

They're just prompts stored in `.claude/commands/`, so the ritual doesn't depend
on my discipline at 11pm.

## Rules I'm holding myself to

1. **Exam conditions or it doesn't count.** Every mock: pen, paper, visible clock,
   40 minutes, no dictionary, no phone, no Claude. The exam is handwritten and
   handwriting changes everything.
2. **I write the Dutch.** Claude marks, locates errors, and drills me. It doesn't
   compose my sentences, and it doesn't show me a model answer until I've written
   my own and revised it once.
3. **I mark it before Claude does.** Every time. Nobody marks my work in that
   room, so finding my own errors *is* the skill being tested. The gap between
   what I find and what's there is the number this repo tracks.
4. **Production, never recognition.** Reciting a rule proves nothing — people
   state word order perfectly and then write the sentence wrong.
5. **Patterns, not instances.** An instance can only be corrected. A pattern with
   a named trigger can be drilled.
6. **Nothing is fixed until three clean mocks.** Correcting an error once, with
   unlimited time and someone pointing at it, means nothing.
7. **Session gets recorded or it didn't happen.** `/wrap`, every time.

## Repo layout

| path | what |
|---|---|
| `schrijven/` `spreken/` `luisteren/` `knm/` | one per exam — format, plan, drills, mocks |
| `schrijven/zinnen.md` | phrase bank by topic — every phrase has a slot to fill |
| `app/` | Kaartenbak — the flashcard drill, one standalone HTML file |
| `fouten/logboek.md` | **the target list** — my recurring errors, ranked by points lost |
| `journal/` | what I was thinking, daily, unedited, wrong Dutch intact |
| `concepts/` | one grammar point per file, shared across exams |
| `questions/open.md` | the running list of things I don't get yet |
| `reviews/` | retrospectives and what's due for retest |
| `framework/` | the ritual, and the templates so no session starts blank |
| `CLAUDE.md` | the teaching contract Claude is bound by here |

## Exam

- DUO inburgeringsexamen, A2 — <https://www.inburgeren.nl/>
- Register and book at *Mijn Inburgering*. Booking can take 6+ weeks, so book
  spreken, luisteren, and KNM before schrijven is even finished.
