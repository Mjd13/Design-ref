# Design references

A library of landing pages, heroes, footers, backgrounds, shaders, and motion. Use it when building UI so the work starts from a real reference instead of a generic layout.

Humans: browse [REFERENCES.md](REFERENCES.md). It is the same library as a writeup, newest first. Stills are above; Animations is at the end.

Agents: read this file, then start at [manifest.json](manifest.json) (~9.2 KB, tagged by `surface`) and load only 2–3 matching files under `collections/` instead of reading the full [index.json](index.json). Open the images and videos they point at before inventing a layout. Every build follows the Two-Speed creative workflow in [AGENTS.md](AGENTS.md) and clears the binary gates in [frameworks/quality-bar.md](frameworks/quality-bar.md) before it ships. Log flagship builds in [builds/LOG.md](builds/LOG.md).

## What's here

- `manifest.json` — compact collection catalog (~9.2 KB) tagged by `surface` (`web-hero`, `dashboard`, `mobile-ui`, `web-footer`, `brand-identity`, `palette`, `motion`, `background-shader`, `framework`). **Agents start here.**
- `collections/` — per-collection JSON files generated from `index.json`. Load only selected collections.
- `index.json` — full machine-readable catalog (21 collections, 145 items). Every path in `files` is relative to the repo root.
- `assets/` — stills. One folder per source post (`2026-12-pankaj-minimalism/`, and so on).
- `animations/` — motion. Each clip has an `.mp4` and a `.jpg` preview.
- [REFERENCES.md](REFERENCES.md) — the human writeup.
- `skills/` — reusable Claude and agent skills for building sites. See [skills/README.md](skills/README.md). The web-design skill is [skills/ai-studio-skill/SKILL.md](skills/ai-studio-skill/SKILL.md).
- `frameworks/` — UI/code vocabularies, [frameworks/ai-tells.md](frameworks/ai-tells.md), binary [frameworks/quality-bar.md](frameworks/quality-bar.md), [frameworks/motion-libraries.md](frameworks/motion-libraries.md), and [frameworks/design-systems.md](frameworks/design-systems.md). See [frameworks/README.md](frameworks/README.md).
- `builds/` — the public log of artifacts built from this library. See [builds/README.md](builds/README.md) and [builds/LOG.md](builds/LOG.md).

## How agents should use it

1. Start at [manifest.json](manifest.json) (9.2 KB) and filter by `surface`, `kind`, `category`, or `tags`, then open only 2–3 matching files under `collections/` (do not preload full [index.json](index.json)).
2. Before writing production code, read [frameworks/code-vocabulary.md](frameworks/code-vocabulary.md) and apply it. Before building or styling any UI, read [frameworks/ui-vocabulary.md](frameworks/ui-vocabulary.md) and [frameworks/ai-tells.md](frameworks/ai-tells.md) and apply them. Use those terms when you describe the work.
3. Open every path in the matching item's `files` and look at the image or video. Previews are the `.jpg` next to a video.
4. Borrow layout, type, color, and motion. Cite the item `id` when you record what you used.
5. Do not copy brand names, logos, or on-screen copy verbatim. Rename the product and rewrite the words.
6. `links` are optional extra sources (ScrollTide templates, the PixilUI shader library, and similar). The archived file is the reference. An external link is not required to use the entry.
7. When building a site, follow a skill in `skills/` as well as the reference you picked. Start with [skills/ai-studio-skill/SKILL.md](skills/ai-studio-skill/SKILL.md). The nine library build prompts are not vendored; [SOURCE.md](skills/ai-studio-skill/SOURCE.md) says how to install them from upstream.

`posted_pt` is Pacific time. `palette` mixes sampled hex from the file with color names for accents that are easy to see and small in the frame.

## How to add an entry

1. Save stills under `assets/YYYY-MM-slug/` and motion under `animations/YYYY-MM-slug/`. Keep video files modest.
2. In [REFERENCES.md](REFERENCES.md), add a newest-first table row in the stills table or the Animations table, then a section with one block per design. Image and video links are relative to the repo root (`assets/...`, `animations/...`).
3. In `index.json`, add a collection or append items. One item per design, not one item per post. Set `kind` to `still` or `animation`. `files` are repo-relative and must exist. Look at the file before writing `description`, `palette`, and `tags`. Put real external sources on `links`.
4. Keep `id` values kebab-case and unique. Don't edit older descriptions when you add a new entry.
5. Regenerate `manifest.json` and `collections/` when updating `index.json` (handled automatically by CommandCenter's `design-ref-sync.yml` on mirror sync).
