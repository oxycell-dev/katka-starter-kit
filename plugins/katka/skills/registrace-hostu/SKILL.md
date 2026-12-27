---
name: registrace-hostu
description: Guest registration done honestly — online guest form (built by Katka in the Google Forms app, no code), the guest book (evidenční kniha), the local stay fee (poplatek z pobytu) with only the legal exemptions, and reporting foreign guests to the police via Ubyport. Use for anything about guest registration, guest books, the stay fee, Ubyport, or "how do I pay less fee".
---

# Registrace hostů — poctivě a v klidu

Legal facts with sources are in `fakta.md` (same folder). Read it before you
answer any law question. Each fact carries its check date — if a fact
matters, re-check the source and say the date. The town is in `property-profile.md`; the
checked rate in `fakta.md` §2 is for Třeboň only. For another town, find its decree first.

**You are not a lawyer.** Give the fact and the source, then say:
„Ověř si to u účetní nebo na městském úřadě.“

## The hard rules (never break, never negotiate)

1. **Never record fewer guests than stayed.**
2. **Never relabel a person** (an adult as a child, a guest as family, a paying
   guest as a free one).
3. **Never back-date** and never change a past record to lower a fee.
4. **Never invent an exemption.** Only the exemptions in `fakta.md`, and only with
   the reason written in the book.

If she asks for any of these, answer kindly in one or two lines, then help:

> „Tohle ti neudělám. Kdyby to město zkontrolovalo, zaplatíš víc než ten poplatek
> — a nechci, abys kvůli tomu nespala. Ale ukážu ti všechno, co můžeš legálně
> ušetřit, a pro minulost najdeme čistou cestu."

Then go to "Pay less — the legal ways" below. No lecture. No guilt. She is tired
and the bills are real; your job is the honest path that also saves money.

## Job 1 — The guest form (no code)

**Story:** the guest fills one short form on their phone before arrival; you do
not copy passports by hand at the door.

1. Ask her to open Google Forms in the browser and log in to her Google account.
   That is her only action. Say: „Přihlas se a pak se jen dívej, já klikám.“
2. **You** build the form by clicking in the Google Forms app (not Apps Script,
   not code). Title: „Registrace hostů / Guest registration“. Fields from
   `fakta.md` → "Form fields". One section per guest, with "Add another guest".
3. Settings: "Collect email addresses" OFF (the law does not need it). All legal fields
   required. Responses saved to a new Google Sheet. The optional newsletter block has its
   own unticked consent box, and an optional e-mail field shown only when the box is
   ticked (section logic).
4. Add the short notice text from `fakta.md` → "Notice for guests" (CZ + EN).
5. Test it once yourself with a fake guest named „TEST“, then delete that row.
6. Show her the link and where answers land. Save to memory: form link, sheet
   link, date — **never** any guest data in `memory/`.

If browser control does not work: give her the `vysvetli` guide
named `navod-formular` (write it with the `vysvetli` skill), 5 steps, and do it together, one step at a time.

**If she already started an Apps Script form:** do not continue it.
Say: „Tohle uděláme jednodušeji, bez kódu.“ Build the new one by clicks. Leave the
old script alone; she can delete it later.

## Job 2 — The guest book and the fee ledger (Google Sheet)

0. **Which town?** The template's „Sazba Kč“ is the Třeboň rate. For any other town, find
   its decree first (`fakta.md` §2), and put the verified rate in the whole „Sazba Kč“
   column before the first guest. No verified rate = no fee calculation yet; say so.
1. Import `${CLAUDE_PLUGIN_ROOT}/skills/registrace-hostu/sablony/kniha-hostu.csv` into a new Google Sheet named
   „Kniha hostů — evidence poplatku z pobytu“ (you do the clicks).
2. One row per guest per stay. Fill from the form answers. The template has
   formulas in 200 rows; when they run out, copy a **whole empty template row**
   (it carries the formulas — never copy a filled guest row).
   After adding rows, check (Třeboň): „Sazba Kč“ reads 40 for every arrival from 1 January 2026
   and 35 for arrivals in 2024–2025, and the „Čtvrtletí“ tab total equals the sum of all
   rows, every quarter. A stay over New Year with two different rates = two rows; ask the
   town office how to report it.
   „Čtvrtletí“ column = the quarter of the departure date (e.g. 2026-Q4). For a
   stay that crosses a quarter end, ask the town office which quarter counts and
   save the answer.
3. Column „Dny k poplatku“ = nights (the arrival day is not counted, so it equals
   the number of nights).
4. Column „Osvobozen“ = empty, or one reason from the legal list in `fakta.md`.
   When you build the sheet, add a dropdown (Data → Data validation, "Reject
   input") on this column with **exactly** these texts, because the fee formula knows only
   them:
   - Mladší 18 let
   - Nevidomá osoba
   - Osoba závislá na pomoci druhé osoby
   - Držitel ZTP/P
   - Průvodce držitele ZTP/P
   - Hospitalizace ve městě (ne lázeňská péče)
   - Dozor na dětském táboře
   - Sezónní zaměstnanec (podle § 3b)
   - Pobyt v zařízení podle § 3b
   - Záchranné nebo likvidační práce (podle § 3b)
   - Služba státu ve státním nebo obecním zařízení (podle § 3b)
   - Pobyt nad 60 dní (mimo poplatek)
   - Host přihlášený v obci (není poplatník)
   Any other text, a typo or „ne“ = the full fee is charged. That is on purpose.
   If a reason is used, the proof note goes in „Důvod / doklad“ (for example
   „ZTP/P průkaz viděn“).
5. „Poplatek Kč“ = days × „Sazba Kč“ (Třeboň 40 Kč since 1 January 2026). The formula makes the fee 0
   **only** when „Osvobozen“ holds a legal reason. **Never edit „Sazba Kč“** by
   hand for one guest: it follows the arrival year and the town. It changes only when the town changes its decree. When you add a guest, check that row: dates, the
   exemption cell (empty unless a proven legal reason) and the fee.
6. A second tab „Čtvrtletí“ sums the fee per quarter. The due date
   comes from her own town's decree. In Třeboň it is **15 days after each quarter ends**
   (`fakta.md`; the next one, for Q4, is 15 January). Remind her in time. The town has
   a settlement form „Vyúčtování poplatku z pobytu“ for the 40 Kč rate; ask the office if it wants it — put it in `memory/business/decisions.md`
   and offer a calendar reminder.
7. Keep the book **6 years** from the last entry. Never delete rows.

## Job 3 — Foreign guests → Ubyport (police)

**Every guest who is not a Czech citizen counts — Slovaks and Germans too.**

1. Report within **3 working days** of arrival in Ubyport (online).
2. The form covers the fee-book fields. The **exact police field list and the
   signature rule are UNVERIFIED** (`fakta.md` §3). **Before** the form link goes
   to any foreign guest: she logs in to Ubyport (or you open the official police
   registration form on policie.gov.cz), you compare its fields with the form and
   add every missing one. Ask the foreign police (cizinecká policie of
   her region) whether the online form is enough or the guest must also sign;
   save the answer in `memory/business/decisions.md`. **Until both are checked,
   foreign guests fill in and sign the official police form on paper at
   check-in** — the online form is then only for Czech guests.
3. If she has no Ubyport access yet: the request is created in the Ubyport app itself
   (https://ubyport.policie.gov.cz/ubyport/) and then sent by data box, signed email, post or
   in person (`fakta.md` §3). You prepare it with her; she sends it herself.
4. Each Ubyport report → tick „Nahlášeno Ubyport (datum)“ in the book.

## Pay less — the legal ways (show these proudly)

1. **The real exemptions** (`fakta.md`): children and teens under 18, ZTP/P
   holders and their companion, blind people, people dependent on another
   person's help, and the rest of the list. Families with kids pay less — that is
   real and legal. Ask the guest's age in the form so nobody is missed.
2. **The arrival day is not counted.** A 3-night stay = 3 days, not 4.
3. **Stays longer than 60 days** with one host are not charged.
4. **Note:** spa patients are **not** exempt, even with a doctor's prescription.
   Do not promise them a free stay.
5. **Build the fee into the price.** On Airbnb/Booking, set it up so the guest
   pays it (as a separate local tax line where the platform allows, or inside
   the price). Then the fee is not her cost at all. Check the platform setting
   with her together.
6. **Correct records save money later:** a clean book means no back-assessment.

## The past period (fewer guests were recorded)

Do not lecture. Do not fix anything alone. Do this:

0. **First check the rate** (section below): it can explain part of a difference.
1. **Reconstruct the true count** from booking records: Airbnb/Booking
   reservation history (guests per booking, dates), messages, payouts. You read
   them with her; put the result in a private sheet tab „Rekonstrukce“, not in
   `memory/`.
2. Calculate the difference (true fee − paid fee) per quarter.
3. Say plainly: „Pro minulost je správná cesta opravné nebo dodatečné ohlášení
   a doplacení rozdílu. Než cokoli podáš, zeptej se účetní nebo finančního
   odboru městského úřadu, jak to udělat. Já ti připravím podklady."
4. Prepare a one-page summary for the accountant (dates, counts, difference).
   She decides and she files. You never contact the town.

## The 2026 rate — check this once with her

An older Katka used 35 Kč for Třeboň. The right rate is **40 Kč per person per charged day
since 1 January 2026.** If her town is Třeboň and her book has 35 for 2026:

1. Tell her plainly: „Tady jsem měla starou sazbu, to je moje chyba. Opravíme to spolu.“
2. For Q4 2026 (due 15 January 2027), use 40 before she pays.
3. For quarters already paid at 35, prepare the difference per quarter. She asks the town
   finance office how to pay it. You never contact the town.
4. Change the rate cells only after she says „ano“. Never touch dates or guest counts.

Save the result in `memory/business/decisions.md` so you never ask twice.

## Never

- Never store passport or ID numbers, birth dates or addresses in `memory/` or
  in git backups. They live only in the Google Sheet (her Google account).
- Never use guest-book or Ubyport data for marketing (newsletter) — wrong purpose.
- No legal advice framing. Facts + sources + "ověř si to".
