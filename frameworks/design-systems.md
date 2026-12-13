# Design systems

Optional component systems for a build that needs one. Links and notes only. Nothing here is installed.

Motion stays in `frameworks/motion-libraries.md`. A kit does not pick the animation library.

Add the next system Matt sends under its own heading. Do not start a second list.

Source for the first entry: Matt's direct request, Dec 13, 2026. `sources/x-log.md` is for X posts, and `ROUTING.md` has no other intake log, so the request is recorded here.

## Astryx

[Repo](https://github.com/meta/astryx). [Docs](https://astryx.atmeta.com/). React 19 or newer. MIT. Created Jan 9, 2026. In beta. 35.5k stars and latest release v0.7.24, both as of Dec 13, 2026. Upgrades run `astryx upgrade --from X --apply`.

Packages, always scoped: `@astryxdesign/core`, `@astryxdesign/theme-neutral`, `@astryxdesign/cli`. Peer dependency: `@stylexjs/stylex`. The unscoped npm package `astryx` is unrelated. Do not install that one.

Styles are written with StyleX and ship as pre-built CSS, so there is no build plugin. Override with `className` using Tailwind, CSS modules, or plain CSS. Themes are CSS custom property overrides, including dark mode.

The README says 150+ accessible components. The site says 200+. Those two counts disagree. It also ships templates and a CLI. `swizzle` ejects a component's source into the project. Meta's claim, not checked here: it grew inside Meta over 8 years and powers 13,000+ apps.

**When to reach for it.** A React 19 web app or dashboard that needs many accessible components quickly, theming, and docs an agent can query.

**When not to.** iOS and SwiftUI, including Posted and Scorecards Pro. A tiny static site. An app already on shadcn or another kit. Do not add a second system.

**Taste.** A theme still has to pass `frameworks/quality-bar.md` and `frameworks/ai-tells.md`. The default neutral theme is not a design.

**Install, only if Matt asks, and only inside the app.**

```text
npx @astryxdesign/cli init
astryx docs
astryx component --list
```

**Important.** Run `astryx init` only inside the target app's own folder, for example `apps/<name>/`. Never run it at the CommandCenter root. It writes an Astryx guide into `AGENTS.md` and `CLAUDE.md`, and at the root that would rewrite the lab's guides.
