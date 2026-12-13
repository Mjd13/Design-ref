# Motion libraries

Optional layers for a build that needs motion. Links and notes only. Nothing here is installed. Component systems are `frameworks/design-systems.md`.

Max (@maxinspo), [the post](https://x.com/maxinspo/status/2132094639792423271), Dec 13, 2026, 4:45 AM PT: "Static UI is dead. Feed your agent these 14 repos." That framing is his claim. Stars, license, and last push below are the figures recorded with this filing on 2026-12-13. They are not a live count.

Pick one library per overlapping job. Record the choice in the run's `state.md`. Add the next library Matt sends under the matching layer. Do not start a second list.

Emil Kowalski's design-engineering skill is interaction advice, not a runtime. It stays in `skills/design-skills-kail.md`.

## How motion still has to pass

This catalog adds options. It does not replace the taste bar.

- `frameworks/ui-vocabulary.md` (Micro-interaction): one response to one action. Asking for "animations" is how everything starts moving.
- `frameworks/quality-bar.md`: ship only when every required binary gate for the screen's tier is `PASS` and the Broken list is empty.
- `frameworks/ai-tells.md`: a glow, a gradient wash, or a decorative chart fails when the brief did not ask for it.
- Scrolltide's motion rules are the Motion section of `.claude/skills/scrolltide-ai-studio/house-style.md`: the measured easing curves, durations, scroll as arithmetic on progress, and `prefers-reduced-motion`.

## UI interaction motion

One tween layer per project. Motion if the app is React. Anime.js if it is vanilla JS, CSS, SVG, or canvas. Shifty if the job is a low-level TypeScript engine. Ola only for smoothing a number over time, not as a general animator. TweenJS is the stale one. Do not start new work on it.

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [Motion](https://github.com/motiondivision/motion) (ex Framer Motion) | React and vanilla | MIT | Dec 13, 2026. 36.4k stars | React UI motion: layout, gestures, presence. |
| [Anime.js](https://github.com/juliangarnier/anime) | Vanilla JS | MIT | Dec 8, 2026. 75.7k stars | CSS, SVG, or canvas animation without React. |
| [shifty](https://github.com/jeremyckahn/shifty) | TypeScript | MIT | Dec 6, 2026. 1.7k stars | A low-level tween engine another library can sit on. |
| [TweenJS](https://github.com/CreateJS/TweenJS) | JavaScript | MIT | Dec 17, 2023. 3.6k stars. Stale | An existing CreateJS project. Not a new default. |
| [ola](https://github.com/franciscop/ola) | JavaScript | MIT | Oct 24, 2026. 2.0k stars | A value that should ease toward a target, such as a cursor. |

## Agent and app UI kits

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [affectUI](https://github.com/flohoeller/affectui) | React 19 | MIT | Dec 13, 2026. 1.3k stars | Agent UI: trees, tool calls, traces, approvals, plus motion and illustrations. shadcn and MCP install. A skill is bundled. |

Do not install the bundled skill until `skills/skill-inspector` has reviewed it. Do not connect its MCP server without Matt's go. A Pro tier exists. Do not assume the free install includes every component. Its shimmer, grid-background, and glow illustrations are the decoration tells in `frameworks/ai-tells.md`. They are not the default.

## Designer-made animation

Playback of an After Effects JSON file. Web and iOS are the same idea on different stacks. This is not a tween library.

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [lottie-web](https://github.com/airbnb/lottie-web) | Web | MIT | Sep 1, 2025. 32.9k stars | A designer already exported a Lottie JSON for the web. |
| [lottie-ios](https://github.com/airbnb/lottie-ios) | iOS | Apache-2.0 | Nov 30, 2026 | The same JSON on iOS. Posted and Scorecards Pro use this one, not the web player. |

## Canvas and 2D graphics

Pick one. Konva when the surface is an editor, a whiteboard, or drag and drop. two.js when the drawing has to target SVG, canvas, or WebGL from one API.

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [Konva](https://github.com/konvajs/konva) | HTML5 canvas | MIT | Dec 9, 2026. 15.1k stars | A scene graph with hit targets, drag, and layers. |
| [two.js](https://github.com/jonobr1/two.js) | SVG, canvas, WebGL | MIT | Dec 11, 2026. 8.9k stars | 2D drawing that should not be locked to one renderer. |

## 3D and WebGL

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [LUME](https://github.com/lume/lume) | HTML, CSS3D, WebGL / Three.js | MIT | Dec 12, 2026. 1.7k stars | 3D as HTML elements. Not a substitute for Konva or two.js. |

## Programmatic video

One video stack per project. Remotion when the video is React. Motion Canvas when the explainer is TypeScript. Manim when it is math in Python. These are not UI tween libraries.

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [Remotion skills](https://github.com/remotion-dev/skills) | React video. 14 agent skills | No license file in the skills repo. Remotion itself is free for individuals and for companies of up to 3 people | Dec 7, 2026. 9.3k stars | A demo, preview, or product video rendered from React. Do not vendor the skills. |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript | MIT | Jul 2, 2026. 20.9k stars | An animated explainer written as TypeScript. |
| [Manim](https://github.com/ManimCommunity/manim) | Python | MIT | Dec 13, 2026. 44.0k stars | A math or explainer video, not a web UI. |

## Export utilities

| Library | Stack | License | Last push | Reach for it when |
|---|---|---|---|---|
| [gifenc](https://github.com/mattdesl/gifenc) | JavaScript | MIT | Sep 19, 2024. 452 stars | Encoding a GIF. Last push is 2024. It is an encoder, not an animator. |

## Later

Append the next library under the layer it belongs to. Keep the pick-one note when it overlaps a row already here.
