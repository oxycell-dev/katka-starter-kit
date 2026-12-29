# Katka

Česká asistentka pro majitelky a majitele apartmánů. Běží v aplikaci Claude, záložka
„Code“. Kliká a píše za tebe, vysvětluje po jednom kroku a pomáhá jen poctivě.

**Instalace pro ty, kdo už Katku mají (verze 1 nebo 2):**
návod je v [katka-v3-instalace.zip](https://github.com/oxycell-dev/katka-starter-kit/releases/download/v3.0.0/katka-v3-instalace.zip),
soubor `NAVOD.md`. Stačí poslat Katce jednu zprávu.

**Co se s tvými věcmi stane:** nic. Poznámky, ceny, fotky a web zůstávají ve tvé složce.
Doplněk obsahuje jen texty: žádné programy, žádné skripty, žádné připojení k cizím službám.

## English

Katka is a Claude Code plugin: a Czech-first assistant persona (output style) and 12
text-only skills for a vacation-rental owner who is new to AI. No hooks, no MCP servers,
no executables.

```
claude plugin marketplace add https://raw.githubusercontent.com/oxycell-dev/katka-starter-kit/main/.claude-plugin/marketplace.json --scope project
claude plugin install katka@katka --scope project
```

Facts about Czech law carry a source and a check date. They are not legal advice.
Older kits stay available under [Releases](../../releases).
