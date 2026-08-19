# How this works — the ritual, explained

Read this if you've forgotten what the commands do or how a session runs.
The root `README.md` is the map; `CLAUDE.md` is the contract Claude is bound by;
this is the walkthrough.

Adapted from a framework built for a programming course. Most of it transferred
unchanged. The parts that had to change are at the bottom — they're the
interesting bit.

---

## Cheat sheet

| command | when | how long |
|---|---|---|
| `/start <topic>` | sitting down | ~6 min |
| `/checkpoint <what happened>` | mid-session, when something confuses or clicks | ~30 sec |
| `/wrap` | before getting up — **mandatory** | ~7 min |
| `/schrijf [type]` | one timed writing task, marked | ~15 min |
| `/mock [n]` | full 40-min exam under real conditions | ~70 min |
| `/explain <concept>` | test yourself on a grammar point | ~5 min |
| `/review` | weekly, or mid-sprint audit | ~30 min |

**If you remember nothing else:** `/start` when you sit down, `/wrap` before you
get up. Everything else is optional. Miss `/wrap` and the day leaves no trace.

---

## What a "command" actually is

Each file in `.claude/commands/` is **just a prompt written down in advance.**
When you type `/wrap`, Claude Code reads `.claude/commands/wrap.md` and injects
its contents into the conversation as instructions.

That's the whole trick. `/wrap` is identical to typing out:

> "Make me write three sentences cold, ask me how many errors I think are in them
> before you mark them, grade me honestly against the DUO rubric, write today's
> journal in my voice keeping my wrong Dutch exactly as I wrote it, update the
> concept notes with a confidence score, and update the fouten log."

...every single day, without forgetting a step, without shortening it when you're
tired. **The commands exist so the ritual doesn't depend on your discipline at
11pm.** You type six characters; the file remembers the other 400 words.

You type them in the chat like a normal message.

---

## One real session, start to end

Say tonight is the email structure and you have an hour.

### `/start e-mail structuur` — ~6 min

First I ask which tier you're doing — VLOER, KERN, or EXTRA. Your time varies, so
the plan does too, and I size the session to your answer without arguing you
upward.

**Then cold retrieval.** No notes. And **production, not recognition** — I don't
ask "is this sentence correct?", because you'd get 50% by guessing and learn
nothing:

> **Me:** Write me a sentence saying you can't come on Friday because you have to
> work.
> **You:** *Ik kan niet komen op vrijdag omdat ik moet werken.*
> **Me:** Word order's right in the main clause. Look at the bijzin — where did
> the verbs land, and where does `omdat` want them? — ⚠️ shaky, `bijzin-volgorde`
> stays at 2.

Three to five of those, pulled from your fouten log. **Failing one is fine and
expected** — that's the system locating the soft spot, which is the entire job.

**Then FRAME.** I create `journal/2026-08-22.md` and ask three questions, and I
**do not correct any answer**:

> **Me:** Before we open anything — what do you already think you know about how
> a Dutch email is structured?
> **You:** you start with beste and end with groetjes? and something in between
> **Me:** Predict: what do you think loses more points — a grammar mistake, or
> forgetting to answer one of the bullet points?
> **You:** grammar probably, that's the hard part

Your guess goes in the journal **verbatim and uncorrected**. Forty minutes later,
when you find out that a missed bullet point is one of the most expensive things
on the paper and a wrong article barely registers, that recorded guess becomes
the moment the lesson actually lands. Correcting it now would destroy it.

### The middle — ~35 min

You write Dutch, by hand, on a clock. I mark it. I don't write your sentences —
when you're stuck I'll tell you *one of these six words is in the wrong place*
before I ever tell you which one.

**Before I mark anything, you mark it yourself.** Every time:

> **Me:** How many errors are in there, and where?
> **You:** two, maybe? the verb in the second sentence feels wrong
> **Me:** You found one of five.

That gap — errors you find vs. errors that are there — is the number this whole
repo tracks. **In the exam nobody marks your work.** Detecting your own errors is
not preparation for the skill; it *is* the skill.

**`/checkpoint` is optional, for the interesting moments only:**

> **You:** `/checkpoint i keep writing omdat sentences with the verb in the middle
> even though i know the rule`

I file it as a pattern in the fouten log, add it to `questions/open.md`, reply in
one line, and shut up. **That's the point** — it captures the confusion while
you're still inside it, without derailing you. Twenty minutes later, once it's
fixed, you will no longer be able to reconstruct what you believed at that moment.

Zero checkpoints in a session is fine. Four is fine too.

### `/wrap` — ~7 min, mandatory

> **Me:** Notes closed. Three sentences: cancel a dentist appointment, ask for a
> new one next week, apologise. Go.

You write, I don't help. Then I ask what's wrong with it *before* I tell you.
Then I grade against *would this score points*, not *did it improve* — with
specifics, like "every bullet answered, but you opened with `Beste` and closed
with `groetjes`, and mixing registers like that costs more than the two verb
errors did."

Then I write the journal. **Your phrasings, your wrong Dutch quoted exactly as
you wrote it**, corrections noted *beside* the original rather than replacing it.
I update `concepts/` and set confidence from what you **produced**, not what you
claim and not what you recognised. Errors go to the fouten log as patterns.

The entry ends with a specific next move: *"Next session starts with: three
sentences beginning with a time word — check where the verb landed."*

### After that hour, on disk

```
journal/2026-08-22.md          your head, today, unedited
concepts/email-skelet.md       confidence: 2, retest in 2 days (sprint interval)
fouten/logboek.md              F-03 u/je mixing → ▮▮ (2)
schrijven/drills/...           what you actually wrote
questions/open.md              🔴 "when is groetjes okay and when isn't it?"
```

Next time you `/start`, that overdue note is the first thing I test you on. The
loop closes itself.

---

## `/mock` — the only real measurement

Everything else is practice. `/mock` is the measurement, and it only counts under
real conditions: **pen and paper, 40 minutes on a visible clock, no dictionary,
no phone, no me.**

The medium matters more than it sounds. The exam is handwritten, and handwriting
removes spellcheck, removes silent revision, and puts a real speed limit on 40
minutes. A typed practice run trains a different skill from the one being graded.
If you type it, I log it as a drill and say so.

## `/schrijf` — one task, for a short day

The small version. One task, 5–12 minutes depending on type, marked the same way,
same self-correction pass first. This is the VLOER-day workhorse.

## `/review` — weekly, or as a mid-sprint audit

Retests what's decayed, audits the fouten log into *dying / stubborn / new*,
closes questions that quietly answered themselves, and writes a retrospective.

The one question it exists to ask: **are you getting better at writing Dutch, or
just better at being corrected?**

---

## Why the pieces are shaped this way

- **Self-correction before correction** — nobody marks your work in that room, so
  finding your own errors *is* the exam skill. Hence the guess before every
  marking, and hence tracking the gap as the headline number.
- **Production, never recognition** — people recite word-order rules perfectly
  and then write the sentence wrong. A retest is always "write me a sentence
  where...", never "is this correct?".
- **Predict before you learn** — a corrected wrong guess encodes far better than
  a clean fact. Hence FRAME, and hence me refusing to correct you during it.
- **Patterns, not instances** — an instance can only be corrected; a pattern with
  a named trigger can be drilled and can be checked for in the last five minutes
  of the exam.
- **Exam conditions or it doesn't count** — practice without the constraints
  trains a skill that isn't the one being tested.

**Journal is history** — append-only, never tidied, wrong Dutch preserved exactly.
**Concepts are current state** — rewritten from memory, never edited in place.
**Fouten is the target list** — ranked by points lost, nothing dies on fewer than
three clean mocks.
**Questions are the frontier** — a healthy list always has open items.

## What Claude will and won't do

- **Won't** write your Dutch. Marks it, tells you where an error is before what
  it is, asks what a word is doing there.
- **Won't** show you a model answer before you've written your own and revised it
  once. After that, gladly — a model is useful for contrast, and useless as a
  substitute for the attempt.
- **Won't** answer straight away when you're stuck. Locate → category → rule →
  half → full, one step per exchange.
- **Will** hand it over instantly if you say **"just tell me"** — no friction, no
  lecture. It gets logged and retested later, that's all.
- **Will** grade honestly against the rubric. Confidence scores are my judgment of
  what you produced, not your self-report.
- **Will** keep your voice in the journal — your wrong Dutch quoted exactly as
  written, nothing silently fixed.

All of that lives in `CLAUDE.md`. If something about how I teach is annoying,
edit that file — it's meant to change as you learn what works for you.

---

## What changed from the programming version

Worth recording, because the same adaptation will be needed again for spreken,
luisteren, and KNM.

| there | here | why |
|---|---|---|
| "they write the code" | "they write the Dutch" | same rule, and the model-answer exception is new: a model is genuinely useful for a writing exam, but only *after* the attempt |
| explain the concept from memory | explain it, **then produce three sentences** | a fluent explanation of a grammar rule predicts almost nothing about whether you'll write it correctly |
| `blog/seeds.md` — confusions harvested for writing | `fouten/logboek.md` — errors as patterns | the end product isn't an essay, it's a pass. Your recurring error list is the highest-leverage study material that exists |
| retest = do you understand it | retest = **produce it, cold, under time** | recognition and production are different skills and only one is graded |
| spaced repetition, 2 days to 3 weeks | same, **compressed to ≤3 days during a sprint** | eight days doesn't have room for a two-week interval |
| one long course, open-ended | four exams, one at a time | `concepts/` is shared; the per-exam folders hold the plan and the work |
| — | **tiers: VLOER / KERN / EXTRA** | available time varies day to day, and a plan that assumes a fixed hour gets abandoned on the first bad day |
| — | **exam conditions are a rule** | there was no clock in the programming version. Here the clock is half the difficulty |
