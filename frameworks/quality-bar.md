# Quality bar

Binary pass/fail gate before UI or production code ships. Aligned with `.claude/lessons/evals-pass-or-fail.md`: **a 1-to-5 score does not say what to fix; every gate is Pass or Fail, and if the reviewer is unsure, it is a Fail.**

Evaluations come from an independent reviewer (`frameworks/reviewer-brief.md`), never from the builder.

## Screen tiers (classify every screen first)

Not every screen has the same job. Never fail a utility screen (6-digit SMS OTP, settings, permissions, pickers) for lacking brand theater.

| Tier | Surfaces | Required gates |
|---|---|---|
| **Hero / Signature** | Landing pages, primary home/dashboard views, key reveal or interactive core screens | All **6 visual gates** + **Domain & data gate** |
| **Utility** | Auth / OTP entry, sign-in forms, settings, standard pickers, dialogs | **Gates 1–4** + **Domain & data gate** (functional, HIG-clean, zero layout/contrast/data bugs) |

## Ship bar (pass/fail)

A build clears the ship bar when **every required gate for its tier is `PASS`** and the **Broken** list is empty. No averaging, no 1–5 math, and no second redundant pass once clean.

### The 6 visual gates

| # | Gate | Tier | PASS | FAIL |
|---|---|---|---|---|
| 1 | **Layout & grid** | Hero + Utility | Clean 8-point rhythm, comfortable whitespace, optical alignment, zero clipping/overlap (including floating bars and keyboards), responsive at smallest viewport. | Cramped edges, arbitrary gaps, clipped labels, hidden CTA, or overflow. |
| 2 | **Hierarchy & affordance** | Hero + Utility | One clear focal point and primary action; interactive controls are unmistakably clickable/tappable (≥ 44×44pt on mobile) with real states. | Competing focal points, flat unstyled links pretending to be buttons, or buried primary action. |
| 3 | **Type, color & contrast** | Hero + Utility | ≤ 5 type sizes (+1 display), body text ≥ 4.5:1 WCAG AA, one accent reserved for working actions, restrained surfaces (no decorative clutter). | Light-grey low-contrast copy, rainbow accents, decorative gradients/glows, or > 6 ad-hoc font sizes. |
| 4 | **States & motion** | Hero + Utility | Real empty, loading (skeleton/inline), error, and active states where the surface has them; motion is purposeful (~150ms ease-out) and respects reduced motion. | Blank empty states, unstyled spinner walls, multi-animation jank, or missing error feedback. |
| 5 | **Free of AI tells** | Hero only | Zero unrequested defaults from `frameworks/ai-tells.md`. Every visual device encodes real information. | Hits on `ai-tells.md` (uppercase mono eyebrows, clipped two-beat copy, SaaS card wallpaper, decorative SVGs/charts). |
| 6 | **Subject depth & distinctiveness** | Hero only | Unmistakably built from the subject's own physical objects and language; borrowed structure from cited references without copying brand names or copy. | Generic template where swapping nouns turns it into any SaaS app, or copied reference copy/branding. |

### Domain & data gate (every screen showing data)

| Gate | PASS | FAIL |
|---|---|---|
| **Data & domain integrity** | Every number, count, total, time, and status derives from one source-of-truth data file and obeys domain rules (no impossible states). | Totals disagree across screens, hardcoded numbers drift, or a domain expert spots an impossible state. |

## Code quality gates (production code)

Apply to every surface the diff actually touches (mark `n/a` when the change has no such surface):

| Gate | PASS | FAIL |
|---|---|---|
| **Idempotent** | Retries produce the same effect; idempotency keys guard writes/charges. | A retry duplicates writes or charges. |
| **Invariant** | Domain rules are named and asserted in code/tests. | Derived totals or rules silently drift. |
| **Tracer bullet** | One thin vertical path works end to end before expanding. | Disconnected half-built layers. |
| **Deep module** | Clean public interface; complexity stays encapsulated inside. | Pass-through wrapper chains. |
| **Seam** | External dependencies swap cleanly for fakes in tests. | Unit tests call live external services. |
| **Guard clause** | Invalid cases return early at the top; happy path reads linearly. | Deeply nested conditionals hiding main logic. |
| **Blast radius** | Diff stays tightly scoped to the problem's module. | Unrelated files churned. |
| **Feature flag** | Risky live replacements ship behind a switch with rollback path. | Irreversible big-bang cutover. |
| **Backoff with jitter** | Retries back off with jitter and a hard cap (max 5). | Tight retry loops hammering upstream. |
| **Golden test** | Known-good output locked in tests before refactoring. | Silent output regressions pass CI. |
| **Single source of truth** | Shared constants/data live in one place and everything reads it. | Copied values drift across files. |
| **Property-based test** | Invariants checked across generated/edge inputs, not 3 happy cases. | Only hand-picked examples tested. |

## Legacy line mapping (for `/build-loop` specs)

`/build-loop` `visual:` checks accept either `ship bar`, a gate name above (`layout & grid`, `hierarchy & affordance`, `type, color & contrast`, `states & motion`, `free of ai tells`, `subject depth & distinctiveness`, `data & domain integrity`), or any individual vocabulary line (`visual hierarchy`, `whitespace`, `8-point grid`, `type scale`, `one accent colour`, `contrast ratio`, `optical alignment`, `empty state`, `skeleton screen`, `micro-interaction`, `affordance`, `restraint`, `reference fidelity`, `distinctiveness`, `subject depth`, `data integrity`, `domain realism`).
