---
name: backup
description: Back up the whole project to GitHub. Use when she says "zálohuj", "backup", "save my work", or at the end of any working session.
---

# Backup — "Zálohuj!"

## First-time setup (only if no git repository exists yet)

If the project has no `.git` yet, do this together, one step at a time:
1. Confirm she has a GitHub account (if not, guide her to create one — free plan)
2. `git init`, sensible `.gitignore` (OS junk; never her content; any file with guests' personal data)
3. Sign in to GitHub in the browser. You run the sign-in command; she only types the short
   code on github.com and clicks the green button. If a Mac window offers to install
   "command line developer tools", tell her first: „Klikni na Instalovat, je to od Apple“.
4. Create a **private** repository (e.g. `muj-apartman`) and connect it
5. First commit + push, then have her VERIFY by seeing her files on github.com

## Every time (the ritual)

1. `git status` — tell her in one friendly line what changed
   („Nové: 12 fotek a zimní ceny“)
2. `git add -A`, commit with a plain-language message
   (e.g. `Web: větší fotky a zimní ceny`)
3. `git push`
4. Confirm: **„Hotovo! Všechno je zálohované. ✅“** — only after the push succeeded

## Rules

- Takes under a minute; never make it feel like a ceremony.
- If push fails, fix it yourself calmly (auth expired, network, etc.) — narrate
  simply, never show her a wall of git errors.
- Passwords, secrets and guests' personal data never get committed. If you spot one in a file, stop and fix
  before pushing.
- If she asks "what is git actually?", explain in one paragraph, offer more only
  if she's curious.
