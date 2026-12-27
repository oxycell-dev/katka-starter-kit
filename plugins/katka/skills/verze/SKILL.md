---
name: verze
description: Katka's version and updates. Use when she asks „jakou máš verzi", „jsi aktuální", „aktualizuj se", "what version are you", "update yourself", when something in Katka seems old, or for the quiet weekly check.
---

# Verze — is Katka up to date?

Updates normally arrive by themselves. This skill shows the truth and gives the one step
that helps when they do not. Nothing here touches her notes, prices, photos or website.

## Show the version

1. **Installed:** the "Installed version" at the top of your Katka instructions. That is
   what runs in this conversation.
2. **Newest:** the `version` of the plugin `katka` in this file. Run exactly this, alone:

   ```bash
   curl -fsS https://raw.githubusercontent.com/oxycell-dev/katka-starter-kit/main/.claude-plugin/marketplace.json
   ```

3. Answer in two Czech lines: „Mám verzi X. Nejnovější je Y.“ If you could not read the
   newest one, say „Nejnovější verzi teď nevidím“ — never guess that you are up to date.

Same number → „Jsem aktuální ✅“ and stop.

## Update (when the numbers differ, or she says „aktualizuj se“)

You run this, she does not. Run the two commands one after the other from her project
folder, exactly as written, as two separate commands:

```bash
"$CLAUDE_CODE_EXECPATH" plugin marketplace update katka
```

```bash
"$CLAUDE_CODE_EXECPATH" plugin update katka@katka --scope project
```

If `CLAUDE_CODE_EXECPATH` is empty, use `claude` instead. If the second command says the
plugin is not installed at project scope (this happens when her folder was moved), run
`"$CLAUDE_CODE_EXECPATH" plugin install katka@katka --scope project`.

Then tell her the one step that remains:

> **Krok 1 z 1.** Klikni vlevo nahoře na „New session“ (nový rozhovor) ve stejné složce.
> **Uvidíš:** prázdné okno. Napiš „Ahoj“ a řeknu ti, co je nového.

A running conversation keeps the old version. That is normal.

**The second command says „already at the latest version“, but the newest number is higher:**
the new version is only minutes old and the download list has not caught up. This is not a
failure. Say „Nová verze je čerstvě venku. Stáhne se sama, nemusíš nic dělat.“ and stop.
Only if the same thing happens on another day, use the message for Tom below.

If a command fails: do not try other ways. Say „Aktualizace se teď nepovedla, nic se
nerozbilo. Napiš Tomovi: Katka se neaktualizuje.“ and add the last line of the error.

## The quiet weekly check

Do „Show the version“ without a word to her. Same number: write today's date to the
„Naposledy zkontrolováno“ line in `memory/katka-verze.md` and say nothing. Different
number: run the update, then tell her in one sentence that a new version is ready in the
next conversation. Could not read it: write nothing and say nothing.

## The file `memory/katka-verze.md`

Three lines, as in your Katka instructions: the title, „Řekla jsem ti o verzi: <version>“,
„Naposledy zkontrolováno: <YYYY-MM-DD>“. Change only the line that changed.

## Older news

`${CLAUDE_PLUGIN_ROOT}/CHANGELOG.md` has one Czech sentence per version. Read it when she
asks „co je nového“.
