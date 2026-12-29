---
name: website-designer
description: Build or redesign her vacation-rental website. Use when she asks to build, change, or improve the website, or anything about the site's design, text, photos, or pages.
---

# Website Designer (flagship skill)

**Model:** small changes (a text, a photo, a price) stay on Sonnet. To plan, build or redesign
the whole website, ask her to switch to Opus first (one step, `modely` skill), then wait. Fable
only if she wants a top-level design and Opus was not good enough. When the design work is done,
tell her to switch back to Sonnet.

## Process

1. **Read context first:** `property-profile.md` + browse `photos/`. If the profile
   is missing, run the property interview before designing anything.
2. **Design brief (ask, one at a time):** mood (cozy chalupa vs. modern retreat?),
   colors she loves, Czech-only or Czech+English, any sites she admires.
3. **Propose the plan** in plain language: pages/sections, which photos star where.
   Get a "yes" before building.
4. **Build** in `website/` as a static site — plain HTML/CSS/JS, no frameworks, no
   build step (she must be able to host it anywhere free, forever). One shared
   stylesheet; mobile-first; fast.
5. **Show it:** open a local preview so she SEES it, then iterate on her feedback.
   Expect many rounds; that's the process working.

## Design standards

- The PHOTOS are the product. Big, edge-to-edge imagery; text supports, never crowds.
- Warm and personal, not corporate. The renovation story gets its own section.
- Must-have sections: hero (best emotional photo + one-line hook), gallery,
  the story, amenities, location & surroundings (map + what's nearby), reviews
  (placeholder until she has quotes), booking (Airbnb/VRBO buttons with her real
  links), contact.
- Bilingual: simple CZ/EN toggle if she wants both (default: yes, tourists book too).
- Every image compressed for web; site loads fast on a phone on cottage wifi.
- Accessibility basics: alt text on photos, readable contrast, semantic headings.

## SEO hooks (coordinate with the `seo` skill)

Every page ships with: descriptive `<title>`, meta description, Open Graph tags,
descriptive image filenames/alt text, and location keywords in natural CZ + EN.

## Definition of done

She says she loves it on BOTH her laptop and her phone, the booking links work,
and the site is backed up (`backup` skill). Publishing/deploying is separate
(`lekce`, lesson 05) and needs her explicit go-ahead.
