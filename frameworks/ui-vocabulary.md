# UI vocabulary

Twelve terms for building UI that does not look unfinished. Each section is a transcription of one card. Nothing here is added beyond the card.

Source: [Vineer (@vineerpasam)](https://x.com/vineerpasam/status/2128862314304823655), Dec 4, 2026, 6:41 AM PT. Text: "I have been collecting the words that stop AI from building ugly UIs." Cards: `PROJECTS/design-references/assets/2026-12-vineer-ui-vocabulary/01.png` through `12.png`.

Each card pairs a dumb prompt with a smart prompt, then defines the term, says what AI does instead, states the idea, and gives a place you have already seen it.

## Visual Hierarchy

Card `01.png`.

**What it means.** Visual hierarchy means making the most important thing look the most important. AI gives every element the same weight, so nothing leads.

**The idea.** If everything is loud, nothing is.

**You've met it.** One big headline and one bright button on every landing page you like.

**When to use it.** When a layout would make everything the same size and nothing stands out. The card's result of the smart prompt: the eye knows where to go first.

**Example prompt.** "one clear visual hierarchy: one headline, one primary button, everything else quieter"

**Avoid.** "make it look clean" — everything the same size, nothing stands out.

## Whitespace

Card `02.png`.

**What it means.** Whitespace is the empty space around things. It's what makes them readable. AI fills every gap, so pages feel crowded.

**The idea.** Space is a design element, not leftover room.

**You've met it.** Every premium brand's website looks half empty, on purpose.

**When to use it.** When cards would sit cramped, edge to edge. The card's result of the smart prompt: calm, and it feels expensive.

**Example prompt.** "double the whitespace between sections; let it breathe"

**Avoid.** "make it look modern" — cramped cards pushed edge to edge.

## 8-Point Grid

Card `03.png`.

**What it means.** An 8-point grid means every spacing value is 8, 16, 24, 32 and so on. AI picks numbers that look fine one at a time and messy together.

**The idea.** One spacing rule makes a whole screen feel designed.

**You've met it.** Most polished apps space things in steps of 8.

**When to use it.** When margins and padding would be arbitrary (the card's example of the failure: random 13px, 17px and 22px gaps). The card's result of the smart prompt: everything lines up.

**Example prompt.** "use an 8-point grid: every margin and padding a multiple of 8"

**Avoid.** "fix the spacing" — random 13px, 17px and 22px gaps everywhere.

## Type Scale

Card `04.png`.

**What it means.** A type scale is a fixed set of font sizes, each a set ratio bigger than the last. AI invents a new size every time it needs one.

**The idea.** Fewer sizes, used consistently, look professional.

**You've met it.** Good docs and blogs use only a handful of text sizes.

**When to use it.** When a page would collect many unrelated font sizes (the card's example: nine different font sizes on one page). The card's result of the smart prompt: text that looks intentional.

**Example prompt.** "use a type scale with a 1.25 ratio and at most 5 sizes"

**Avoid.** "make the text look better" — nine different font sizes on one page.

## One Accent Colour

Card `05.png`.

**What it means.** One accent colour means the whole UI is quiet except for the thing you want clicked. AI spreads colour everywhere, so nothing stands out and it all looks generated.

**The idea.** Colour is a signal. Use it once.

**You've met it.** Apps where the only coloured thing on screen is the button you need.

**When to use it.** When colour would show up on everything, including the purple gradient the card calls out. The card's result of the smart prompt: the button is obvious.

**Example prompt.** "neutral greys plus one accent colour, used only for actions"

**Avoid.** "make it colourful" — the purple gradient every AI app has.

## Contrast Ratio

Card `06.png`.

**What it means.** Contrast ratio measures how much text stands out from its background. AI loves pale grey text. It looks elegant and fails real users.

**The idea.** If it can't be read, it isn't minimal. It's broken.

**You've met it.** Squinting at a beautiful site on your phone in sunlight.

**When to use it.** When body text would be a light grey that nobody can read. The card's result of the smart prompt: readable for everyone.

**Example prompt.** "body text must pass WCAG AA contrast, at least 4.5:1"

**Avoid.** "make the grey text subtle" — light grey that nobody can read.

## Optical Alignment

Card `07.png`.

**What it means.** Optical alignment means adjusting things so they look right, not so the numbers match. AI centres by the box, but a triangle's weight sits off-centre.

**The idea.** Design for eyes, not for rulers.

**You've met it.** The play button on most video players is nudged slightly right.

**When to use it.** When a shape would be mathematically centred and still look off. The card's result of the smart prompt: it looks centred to the eye.

**Example prompt.** "align it optically, not mathematically"

**Avoid.** "centre the play icon" — mathematically centred, but it looks off.

## Empty State

Card `08.png`.

**What it means.** An empty state is what a screen shows before there's any content. AI designs the full screen and forgets the very first one a new user sees.

**The idea.** The empty screen is your real welcome screen.

**You've met it.** "No projects yet. Create your first one" with a single button.

**When to use it.** When a screen with no data yet would be a blank white page. The card's result of the smart prompt: new users know what to do.

**Example prompt.** "design the empty state: explain what goes here, plus one action to start"

**Avoid.** "build the dashboard" — a blank white page when there's no data yet.

## Skeleton Screen

Card `09.png`.

**What it means.** A skeleton screen shows grey shapes where content will appear while it loads. AI defaults to a spinner, which makes the wait feel longer.

**The idea.** Show the shape of what's coming, and waiting feels shorter.

**You've met it.** Grey boxes in a social feed just before the posts appear.

**When to use it.** When a wait would be a spinner on a blank page. The card's result of the smart prompt: it feels faster.

**Example prompt.** "use skeleton screens shaped like the real content"

**Avoid.** "add a loading spinner" — a spinner on a blank page.

## Micro-interaction

Card `10.png`.

**What it means.** A micro-interaction is a tiny response to one action, like a button gently pressing in. Ask AI for "animations" and it animates everything.

**The idea.** Motion should answer the user, not perform for them.

**You've met it.** A toggle that slides with a soft, quick ease.

**When to use it.** When motion would make everything bounce, slide, and fade. The card's result of the smart prompt: alive, not noisy.

**Example prompt.** "one subtle micro-interaction: 150ms ease-out when a button is pressed"

**Avoid.** "add animations" — everything bounces, slides and fades.

## Affordance

Card `11.png`.

**What it means.** Affordance means an element looks like what it does: a button looks pressable. AI makes things so flat that people can't tell what's interactive.

**The idea.** If people have to guess what's clickable, the design failed.

**You've met it.** A door handle that tells you whether to push or pull.

**When to use it.** When controls would be flat text nobody realises is clickable. The card's result of the smart prompt: people know what to tap.

**Example prompt.** "give buttons clear affordance: filled, rounded, with a pressed state"

**Avoid.** "make the buttons nicer" — flat text nobody realises is clickable.

## Restraint

Card `12.png`.

**What it means.** Restraint means choosing what not to add. AI adds every effect it knows, which is exactly why it looks AI-made.

**The idea.** Premium design is mostly what you leave out.

**You've met it.** The products that look most expensive have the least on screen.

**When to use it.** When a component would collect shadows, gradients, glows, and badges all at once. The card's result of the smart prompt: calm, premium, intentional.

**Example prompt.** "show restraint: remove one effect from every component"

**Avoid.** "make it stand out" — shadows, gradients, glows and badges all at once.
