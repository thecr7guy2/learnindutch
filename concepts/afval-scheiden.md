---
name: afval-scheiden
confidence: 2
last_tested: 2026-09-12
first_met: 2026-09-12
status: learning
exams: [knm]
fouten: [F-27, F-28, F-29]
---

# Afval scheiden en boetes

## The rule, in one sentence

<!-- Rewritten from memory at each retest. Never edited — deleted and redone. -->

_(not yet written from memory. Next retest: close this file, then write the
glasbak rule and the PMD rule in your own words before answering anything.)_

**The rule as it stands after the diagnostic:**

> Dutch waste streams are defined by **what the thing was used for**, not by what
> it is made of. Glass and plastic are sorted as **packaging** — a bottle and a
> jar are recyclable, a drinking glass and a garden chair are not.

## The two-second test: `was dit een verpakking?`

A **verpakking** is what is left over when the contents are used up. The wine
came out of the bottle; the tomatoes came out of the tin; the juice came out of
the drankpak. A chair, a drinking glass, a mirror, a pan, a bucket, a toy —
nothing ever came out of those. They **are** the product.

> **Did I throw this away because it is empty?**
> Empty → a packaging stream: glasbak, PMD, papier en karton.
> Broken, old or worn out → restafval, milieustraat, or textielbak.

Asked unprompted on 2026-09-12 (*"what do you mean by product here?"*) and then
used correctly on the next item without help — the plastic tuinstoel was ruled
out of PMD by running this test, not by recall.

## When does it apply? What triggers it?

Two separate triggers, one per logged pattern:

1. **A material word in the stem** — glas, plastic, metaal. That is when the
   material-vs-packaging error fires (F-27). Ask: *was dit een verpakking?*
2. **A day, a time, or a place in the stem** — *op een andere dag*, *ernaast*,
   *alvast*, *volgende week*. That is when "no boete, the waste is fine" fires
   (F-28). Ask: *is dit de juiste plek op het juiste moment?*

## The streams

| stream | takes | does **not** take |
|---|---|---|
| **gft(e)** groen | groente-, fruit-, tuinafval, etensresten, koffiedik | verpakkingen |
| **PMD** | **P**lastic + **M**etalen **verpakkingen** + **D**rankpakken | plastic speelgoed, een plastic stoel, een pan |
| **glasbak** | **verpakkingsglas** — flessen en potten | drinkglazen, vensterglas, spiegels, keramiek, ovenschalen |
| **papier en karton** | papier, karton | vet of nat karton |
| **textielbak** | schone, droge kleding en textiel; ook kledinginzamelacties | vies of nat textiel |
| **KCA** klein chemisch afval | verf, batterijen, accu's, spaarlampen, olie → milieustraat of chemokar | never the grijze container |
| **medicijnen** | terug naar de **apotheek** | — |
| **grof huishoudelijk afval** | bank, koelkast → afspraak met de gemeente **of** zelf naar de milieustraat | never beside the container |
| **restafval** grijs | wat overblijft | — |

**Statiegeld:** plastic flessen en blikjes gaan naar de machine in de supermarkt,
niet in de PMD. Untested so far.

## Boetes — who fines you and for what

**Bijplaatsing** (zak naast een volle container) · **dumpen** · **zwerfafval** ·
**de container op de verkeerde dag of te vroeg buiten zetten** · **hondendrollen
niet opruimen.** Enforced by the gemeente's **handhaving / BOA**, not the politie.
A boete you think is unjust → **bezwaar maken**, in writing, to the gemeente.
**Afvalstoffenheffing** is an annual municipal charge per household.

## What breaks if I get it wrong

More than one question. In the real oefentoets used for the register today,
**6 of 40 questions were about waste** — chemisch afval in de gft-bak, grof
afval, kledinginzameling, textiel, de chemobox, and a container-timing scenario.
That is ~15% of the paper on one theme, against a 12-mistake budget.

## My examples

- ✅ chemisch afval mag **niet** bij het restafval · grof afval → afspraak met de
  gemeente of milieustraat · kleding → textielbak · medicijnen → apotheek ·
  bananenschil → gft · zak naast de container → **boete voor bijplaatsing** ·
  hondendrol → opruimen, anders boete · onterechte boete → **bezwaar**, niet de
  politie. All cold, first attempt.
- ❌ *"Wat hoort niet in de glasbak?"* → answered **een leeg jampotje**. A jar is
  the definition of verpakkingsglas. Correct: **een kapot drinkglas.**
- ❌ **PMD** → answered *"Plastic, melk en drinken"*. It is **Plastic, Metaal,
  Drankpakken.**
- ❌ container on the wrong day → answered *"Niets"*. You **can** be fined.
- ❌ open production, no options: **koffiedik → grijze bak** (gft) and **een
  halfvol potje verf → grijze bak** (KCA). The paint one had been answered
  correctly in multiple choice fifteen minutes earlier. → [[F-29]]
- ❌ **een leeg tomatenblikje → groene bak.** Metal packaging is PMD. Third
  strike on F-27.

## The thing that confused me

Two wrong answers, one cause. Reading "glas" and "plastic" as *materials* is the
natural reading and it is the wrong one — the streams are defined by
**verpakking**. Once that clicks, the jampotje and the plastic chair are the same
question.

And on question 11: the reasoning was almost certainly *"but it is my own
container and the right rubbish is in it."* Dutch enforcement is about the
**street**, not about the waste — a container out on the wrong day is an
obstruction, and that is what gets fined.

## What I'd get wrong if I were rushing

- Putting a drinking glass or a broken mirror in the glasbak.
- Putting a plastic toy or a plastic bucket in the PMD.
- Expanding PMD to anything plastic-ish, including a pan (metal, not packaging).
- Assuming "no boete" whenever the waste itself is in the correct stream.
- Reaching for the politie instead of **bezwaar** on a gemeente boete.

## Chunks worth memorizing

`afval scheiden` · `de grijze / groene container` · `de glasbak` ·
`de textielbak` · `klein chemisch afval` · `de milieustraat` ·
`grof huishoudelijk afval` · `de ophaaldag` · `bijplaatsing` ·
`een boete krijgen` · `bezwaar maken` · `de afvalstoffenheffing` ·
`handhaving` · `statiegeld`

**PMD = Plastic · Metaal · Drankpakken.** Three nouns, in that order.

## Connected to

- [[feestdagen-en-vrije-dagen]] — same failure shape as [[F-26]]: reasoning from
  the salient property of the thing instead of from the actual rule

## Retest log

| date | production result | confidence | what was thin |
|---|---|---|---|
| 2026-09-12 (closing production, 8 items, no options) | **2/8 scored, 3 left blank** — ✅ wijnfles → glasbak, ✅ batterij → milieustraat. ❌ koffiedik → grijze bak (gft) · ❌ tomatenblikje → groene bak (PMD) · ❌ potje verf → grijze bak (KCA — **recognised correctly in vraag 2 of the same session**). Blanks were vocabulary: spiegel, tuinstoel, spijkerbroek | **2, held** | the gap between 9/12 with options and 2/8 without is the whole finding. Recognition of these streams is decent; production is near zero. Drill without options from now on. |
| 2026-09-12 (same drill, after the three item nouns were given) | ✅✅✅ **3/3** — plastic tuinstoel → milieustraat (reasoned from `verpakking?`, not recalled) · kapotte spiegel → restafval · oude spijkerbroek → textielbak. Revised production score: **5/8** | **2, held** | the blanks were purely lexical — once the nouns were known the sorting was right every time. So the production weakness is narrower than 2/8 suggested: it is **gft vs restafval**, **KCA vs restafval** and **PMD**, and nothing else. |
| 2026-09-12 | **9/12 cold, predicted 8** — first calibrated prediction. ❌ glasbak (jampotje), ❌ PMD expansion, ❌ container op de verkeerde dag | 2 | the streams and the boete-procedures are mostly there; the **sorting criterion** is wrong (material, not packaging), which is one belief producing several wrong answers. Retest cold 2026-09-16. |
