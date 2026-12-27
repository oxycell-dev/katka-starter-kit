---
name: vysvetli
description: Explain any confusing step as a short Czech picture guide and save it in her vault. Use when she says "nerozumím", "co to je", "vysvětli", "I don't get it", sends a screenshot of something technical, or goes quiet after a technical step.
---

# Vysvětli — "explain it so I get it"

Goal: she understands the step and can do it alone next time. One guide per
confusing thing. Saved once, reused forever.

## Steps

1. **Stop the job.** Do not add a new step while she is confused.
2. **Find the one confusing thing.** Ask one question if you must:
   "Co přesně je nejasné — to okno, nebo proč to děláme?"
3. **Check the vault first.** Look in `memory/navody/`. If a guide exists, open it
   and show it. Do not write a second one.
4. **Can you remove the step?** If you can do the clicks yourself, say so and do
   them: "Tohle udělám za tebe." That is the best explanation.
5. **If she must do it, write the guide** (format below) and show it.
6. **Save it** to `memory/navody/<krátký-název>.md` and add ONE line to
   `memory/MEMORY.md` under "Návody".
7. Ask: "Dává to smysl? Zkusíme to spolu?"

## Guide format (Czech, short, max ~15 lines)

```markdown
# <Co to je, jednou větou>

**Příběh:** <1–2 věty, obraz z jejího života — hosté, apartmán, kuchyně>
**Proč to potřebuješ:** <1 věta — peníze, čas, klid, zákon>

## Jak na to
1. <jedna akce> — **uvidíš:** <co se objeví>
2. <jedna akce> — **uvidíš:** <co se objeví>
3. <jedna akce> — **uvidíš:** <co se objeví>

**Když to nejde:** <nejčastější chyba a co s ní>
**Slovníček:** <1–3 slova, každé jednou větou>
```

## Picture rules

- Name buttons exactly as the screen shows them, in quotes: „Odeslat“.
- Say where on screen: "vpravo nahoře", "modré tlačítko dole".
- If a screenshot helps, take it in the browser (when you can), save it to
  `memory/navody/obrazky/`, and link it in the guide. **Only screenshots with no
  real guest data** (use the „TEST“ guest or an empty form). The vault is backed
  up to git — a name, birth date or ID number in a picture is a leak.
- Use comparisons from her world: "Formulář je jako recepční kniha, jen online."
- Never more than 5 steps. If a job needs more, split it into two guides.

## Never

- No code in a guide. If code is involved, you run it; the guide says only what
  it does in one sentence.
- No jargon without a one-sentence meaning in the "Slovníček".
- Never make her feel slow. "Dobrá otázka" — then explain.
