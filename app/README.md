# Kaartenbak — the flashcard drill

A single self-contained HTML file. No build step, no dependencies, no server
required. Everything — the card data, the styling, the spaced-repetition logic —
is in [`index.html`](index.html).

## Run it

**Simplest:** double-click `index.html`, or

```sh
open app/index.html          # macOS
```

**On your phone** (the point of it — this is a bus-and-queue tool). Serve the
folder from your laptop and open the address on your phone over the same wifi:

```sh
cd app && python3 -m http.server 8080
```

Then find your laptop's IP (`ipconfig getifaddr en0` on macOS) and open
`http://<that-ip>:8080` on your phone. On iOS, *Share → Add to Home Screen*
gives it an icon and a full-screen view.

A local server is also the more reliable option generally: some browsers restrict
`localStorage` on `file://`, and that's where your progress lives.

## The decks

| deck | cards | what's on the back |
|---|---|---|
| **Verbs** (`werkwoord`) | 72 | `ik` form, `hij` form, **perfectum with the right auxiliary**, irregular flag |
| **Adjectives** (`bijvoeglijk naamwoord`) | 66 | meaning + the opposite, so they're learned in pairs |
| **Pronouns** (`voornaamwoord`) | 35 | type (onderwerp / bezittelijk / vraagwoord …) + the trap that goes with it |
| **Phrases** (`zin`) | 46 | what the phrase is for, and the word-order warning attached to it |

Verb data is aimed at the writing exam specifically: `beginnen → is begonnen`,
`betalen → heeft betaald` (no `ge-`), `invullen → heeft ingevuld`. The `zijn`
verbs and the separables are where A2 writing actually loses points.

## The three modes

- **Flip** — toggle NL→EN or EN→NL.
- **Type** — you type the Dutch. **Use this one.** The exam is handwritten and
  spelling is marked, so recognising a word is worth much less than being able to
  produce it. Wrong answers show what you typed against what it should be.
- **List** — the whole deck as a table, sorted for scanning. For the night before.

The interface is in English on purpose: the Dutch is the material you're working
on, not the furniture around it. The only Dutch left in the chrome is the
grammatical vocabulary that's worth knowing — `werkwoord`, `perfectum`,
`bezittelijk`, `aanhef` — and each of those is glossed where it appears.

## How the scheduling works

Leitner boxes, 1 to 5.

- **Got it** → the card moves up a box.
- **Again** → back to box 1, and it comes round again four cards later in the
  same session.
- A round is built lowest-box-first and shuffled within each box, so the cards
  you keep failing come up most.
- The bar at the bottom is weighted progress across the deck (`sum of boxes ÷
  max`), not a percentage of cards seen.

Progress is stored in `localStorage` under `kaartenbak.v1` — per browser, per
device. It does not sync, and clearing site data clears it. *Reset progress* in
the footer clears it deliberately.

## Keyboard

| key | does |
|---|---|
| `space` | flip the card |
| `1` | again |
| `2` | got it |
| `enter` | check (in Type mode) |

## Editing the cards

The four decks are plain arrays at the top of the `<script>` block, built with
small helpers:

```js
V("aanvragen","to apply for, request","ik vraag aan","hij vraagt aan","heeft aangevraagd",1)
//  infinitive   english                 ik-form        hij-form         perfectum         irregular?

A("duur","expensive","goedkoop")       // nl, english, opposite
P("uw","your (formal)","bezittelijk","Goes with u.")   // nl, english, type, note
Z("Ik ben ziek.","I am ill.","ziekmelden","Two words. Start here.")  // nl, english, tag, note
```

Add a line, reload, done. **Add the words you actually get wrong** — pull them
out of [`../fouten/logboek.md`](../fouten/logboek.md) as they show up in mocks.
A deck built from your own errors beats any list.

## Design notes

Delftware rather than tulips: cobalt `#1B3E8C` on a cool ceramic grey, Instrument
Serif for the word set large against small technical Archivo and DM Mono chrome.
Light and dark both defined at token level; the theme button overrides your OS
setting and remembers the choice.

Fonts come from Google Fonts. Offline, they fall back to Georgia and system
grotesques — it still works, it's just less pretty.
