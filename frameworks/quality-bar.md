# Quality bar

Score the artifact before you ship it. Each line is 1 (the card's dumb result) to 5 (the card's smart result). The lines are the principles in [ui-vocabulary.md](ui-vocabulary.md) and [code-vocabulary.md](code-vocabulary.md), plus reference fidelity and distinctiveness. Do not add criteria that are not listed here.

If a line cannot apply to this artifact, mark it `n/a` and leave it out of the average. Do not use `n/a` to skip a line you find hard.

**Ship bar.** No scored line below 3, and the average of the scored lines is at least 4. Otherwise refine and score again.

## UI

1. **Visual hierarchy.** One headline, one primary action, everything else quieter. The eye knows where to go first.
2. **Whitespace.** Space is a design element. Sections can breathe. Cards are not pushed edge to edge.
3. **8-point grid.** Every margin and padding is a multiple of 8. No mixed 13px, 17px, and 22px gaps.
4. **Type scale.** A fixed set of sizes, each a set ratio bigger than the last, and at most 5 sizes.
5. **One accent colour.** Neutral greys, plus one accent used only for actions. Colour is a signal, used once.
6. **Contrast ratio.** Body text passes WCAG AA, at least 4.5:1. Pale grey that nobody can read fails.
7. **Optical alignment.** Things look right to the eye, not only to the bounding box.
8. **Empty state.** A screen with no content yet explains what goes there and offers one action to start.
9. **Skeleton screen.** Loading shows grey shapes of the real content, not a spinner on a blank page.
10. **Micro-interaction.** One subtle response to one action, such as 150ms ease-out when a button is pressed. Not everything bouncing, sliding, and fading.
11. **Affordance.** A control looks like what it does. People know what to tap without guessing.
12. **Restraint.** What you leave out is the design. No shadows, gradients, glows, and badges all at once.

## Code

13. **Idempotent.** Doing the action twice has the same effect as doing it once. A retry does not charge, create, or send twice.
14. **Invariant.** A rule that must always be true is named and checked after every change.
15. **Tracer bullet.** One thin path works from the trigger to the data and back before anything else is built.
16. **Deep module.** One small public entry point. The complexity stays inside.
17. **Seam.** A part that talks to the outside can be swapped for a fake without editing the code around it.
18. **Guard clause.** Bad input returns at the top. The main path reads top to bottom, not inside nested conditions.
19. **Blast radius.** The change touches only the module the problem lives in.
20. **Feature flag.** New behavior can ship switched off and be turned on, or off again, without a redeploy.
21. **Backoff with jitter.** A failed request waits longer each time, at random moments, and stops after a max number of attempts.
22. **Golden test.** Known-good output is saved before a refactor. A quiet change in that output fails a test.
23. **Single source of truth.** Each fact lives in one place. Everything else reads from it.
24. **Property-based test.** A rule is checked against many generated inputs, not a few hand-picked examples.

## Reference and distinctiveness

25. **Reference fidelity.** Layout, type, color, and motion are borrowed from the chosen references. Brand names, logos, and on-screen copy are not copied.
26. **Distinctiveness.** Set next to a generic template, this would not look like that template.
