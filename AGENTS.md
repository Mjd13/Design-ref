# Agents

This repository is a public design reference library and frameworks kit.

## Creative workflow (Two-Speed: One-Shot Turbo vs. Design Loop v2)

Match process weight to the build:

### Lane 1 — One-Shot Turbo (prototypes, demos, micro-apps)
1. Write a 5-line taste kernel: subject object, palette & type, anti-slop check ([frameworks/ai-tells.md](frameworks/ai-tells.md)), optional skim of [manifest.json](manifest.json) (~9.2 KB) + 1–2 files under `collections/`, target stack, done-when.
2. Build directly in runnable target code from one typed fixture file.
3. Render and run **one** fresh binary visual check (no layout breaks, readable contrast & hierarchy, data integrity, zero AI slop, subject fit). Fix any failure once and stop.

### Lane 2 — Design Loop v2 (flagship apps, landing pages, brand systems)
1. **Brief & tier.** Restate goal, audience, and feeling using [frameworks/ui-vocabulary.md](frameworks/ui-vocabulary.md) and [frameworks/code-vocabulary.md](frameworks/code-vocabulary.md). Tag every screen **Hero** or **Utility** ([frameworks/quality-bar.md](frameworks/quality-bar.md)).
2. **Discover.** Start from the subject's own physical objects, then read [manifest.json](manifest.json) and open only 2–3 matching files under `collections/` (3–5 references across at least two collections, including one unexpected pick). Open the image/video files and cite item ids.
3. **Diverge (Loop 0).** Build 2–3 distinct art-direction boards for Hero surfaces (including one 10x option with a verification plan) and pick one.
4. **Build in target code.** Follow [skills/ai-studio-skill/SKILL.md](skills/ai-studio-skill/SKILL.md) (for scroll-driven sites), both vocabulary files, [frameworks/ai-tells.md](frameworks/ai-tells.md), and one source-of-truth data file. Optional catalogs: [frameworks/motion-libraries.md](frameworks/motion-libraries.md) and [frameworks/design-systems.md](frameworks/design-systems.md).
5. **Binary critique.** Render with real fonts and images. A fresh reviewer grades every screen `PASS` or `FAIL` against its tier gates in [frameworks/quality-bar.md](frameworks/quality-bar.md) (Hero = 6 visual gates + Data/Domain; Utility = Gates 1–4 + Data/Domain). The builder does not grade its own work.
6. **Refine (cap: 2 loops).** Fix every `FAIL` gate and broken item while protecting the reviewer's `Keep` element. Stop on the first clean `PASS`, or stop at Loop 2 and rescope.
7. **Log.** Append flagship results to [builds/LOG.md](builds/LOG.md).

## Library and frameworks

- Start discovery at [manifest.json](manifest.json) (compact 9.2 KB, surface-tagged) instead of loading the full 181.2 KB [index.json](index.json), then load only the matching files in `collections/`.
- Read [frameworks/ui-vocabulary.md](frameworks/ui-vocabulary.md) and [frameworks/ai-tells.md](frameworks/ai-tells.md) before styling UI; read [frameworks/code-vocabulary.md](frameworks/code-vocabulary.md) before production code.
