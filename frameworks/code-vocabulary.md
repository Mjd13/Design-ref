# Code vocabulary

Twelve terms for turning generated code into something you can ship. Each section is a transcription of one card. Nothing here is added beyond the card.

Source: [Vineer (@vineerpasam)](https://x.com/vineerpasam/status/2128536866387636702), Dec 3, 2026, 9:08 AM PT. Text: "I have been collecting the words that turn AI slop into production code." Cards: `PROJECTS/design-references/assets/2026-12-vineer-code-vocabulary/01.png` through `12.png`.

Each card pairs a dumb prompt with a smart prompt, then defines the term, says what happens without it, states the idea, and gives a place you have already seen it.

## Idempotent

Card `01.png`.

**What it means.** Idempotent means doing something twice has the same effect as doing it once. Networks fail, so requests get retried. Without it, a retry can charge someone twice.

**The idea.** Anything that can be retried must be safe to repeat.

**You've met it.** Pressing a lift button five times still calls one lift.

**When to use it.** When a retry would charge the card twice. The card's result of the smart prompt: retried 3 times, charged once.

**Example prompt.** "make the payment endpoint idempotent with an idempotency key"

**Avoid.** "handle errors in the payment endpoint" — a retry charges the card twice.

## Invariant

Card `02.png`.

**What it means.** An invariant is a rule that must always be true, no matter what happens. AI can't guess your unwritten rules. Name them, and it protects them.

**The idea.** Say what must never break, not just what to build.

**You've met it.** A chess board always has exactly one king of each colour.

**When to use it.** When a total would drift away from the items. The card's result of the smart prompt: the bug is caught the moment it happens.

**Example prompt.** "invariant: total always equals the sum of item prices. assert it after every change"

**Avoid.** "update the order total" — the total drifts away from the items.

## Tracer Bullet

Card `03.png`.

**What it means.** A tracer bullet is the thinnest version that works end to end, before anything is polished. AI loves building whole layers at once. They rarely fit together.

**The idea.** Connect the ends first, then fill in the middle.

**You've met it.** A rough path through the whole house before decorating any room.

**When to use it.** When a feature would become five half-built layers that don't connect. The card's result of the smart prompt: a thin path that works end to end.

**Example prompt.** "build a tracer bullet: one request from the button to the database and back, nothing else"

**Avoid.** "build the checkout feature" — five half-built layers that don't connect.

## Deep Module

Card `04.png`.

**What it means.** A deep module has a tiny interface and hides a lot of work behind it. AI tends to split code into many shallow pieces you have to learn one by one.

**The idea.** Simple on the outside, powerful on the inside.

**You've met it.** A steering wheel hides the entire steering system.

**When to use it.** When a refactor would produce 20 tiny wrappers that each do almost nothing. The card's result of the smart prompt: one simple entry point.

**Example prompt.** "make this a deep module: one small public function, all the complexity inside"

**Avoid.** "refactor this code" — 20 tiny wrappers that each do almost nothing.

## Seam

Card `05.png`.

**What it means.** A seam is a place where you can swap one part for another without editing the code around it. Without seams, AI-written code calls real services directly and can't be tested safely.

**The idea.** Leave a socket where you'll want to plug in something else.

**You've met it.** A wall socket lets you swap the lamp without rewiring the house.

**When to use it.** When tests would call the real payment provider. The card's result of the smart prompt: fast tests, no real charges.

**Example prompt.** "add a seam so the payment client can be swapped for a fake in tests"

**Avoid.** "add tests for checkout" — tests that call the real payment provider.

## Guard Clause

Card `06.png`.

**What it means.** A guard clause checks for a bad case at the top and exits straight away. Without it, AI wraps the real logic in deeper and deeper conditions.

**The idea.** Deal with the bad cases first, so the main path stays simple.

**You've met it.** A bouncer checks tickets at the door, not in the middle of the room.

**When to use it.** When validation would become six levels of nested if statements. The card's result of the smart prompt: flat code that reads top to bottom.

**Example prompt.** "use guard clauses: return early on invalid input"

**Avoid.** "validate the input" — six levels of nested if statements.

## Blast Radius

Card `07.png`.

**What it means.** Blast radius is how much can break if a change goes wrong. AI happily "improves" code you never mentioned. Every extra file is extra risk.

**The idea.** Make the change as small as the problem.

**You've met it.** A fuse cuts power to one room, not the whole building.

**When to use it.** When a fix would change 40 files, including ones you never mentioned. The card's result of the smart prompt: a small change you can actually review.

**Example prompt.** "keep the blast radius small: only touch the billing module"

**Avoid.** "fix the billing bug" — 40 files changed, including ones you never mentioned.

## Feature Flag

Card `08.png`.

**What it means.** A feature flag ships new code switched off, so you can turn it on later, for some users or all. Without one, a bad change means an emergency rollback.

**The idea.** Separate shipping code from turning it on.

**You've met it.** Wiring a new room but leaving its light switch off until it's ready.

**When to use it.** When replacing the old checkout would delete it with no way back. The card's result of the smart prompt: switch it on, or off again, without redeploying.

**Example prompt.** "put the new checkout behind a feature flag, off by default"

**Avoid.** "replace the old checkout with the new one" — the old one is gone, with no way back.

## Backoff with Jitter

Card `09.png`.

**What it means.** Backoff means waiting longer after each failure. Jitter adds randomness, so clients don't all retry at once. Without it, every client retries at the same second and knocks the server down again.

**The idea.** When something is struggling, give it room to recover.

**You've met it.** When a call won't connect, you wait before redialling.

**When to use it.** When a retry would loop instantly and hammer the server. The card's result of the smart prompt: waits longer each time, at random moments.

**Example prompt.** "retry with exponential backoff and jitter, max 5 attempts"

**Avoid.** "retry if the request fails" — retries instantly in a loop and hammers the server.

## Golden Test

Card `10.png`.

**What it means.** A golden test saves known-good output and checks that future output still matches it. AI refactors can change behaviour in ways nobody notices until a customer does.

**The idea.** Freeze what "correct" looks like before you change anything.

**You've met it.** Photographing a shelf before taking it apart, so you can rebuild it the same.

**When to use it.** When a refactor would let the output quietly change. The card's result of the smart prompt: any change in output fails a test.

**Example prompt.** "add golden tests for the report output before refactoring"

**Avoid.** "refactor the report generator" — the output quietly changes.

## Single Source of Truth

Card `11.png`.

**What it means.** A single source of truth means each fact lives in exactly one place. AI copies values wherever they're needed. Copies drift, and then they disagree.

**The idea.** One fact, one home.

**You've met it.** One shared calendar instead of everyone keeping their own copy.

**When to use it.** When the same price would be copied into five files that drift apart. The card's result of the smart prompt: change it once, correct everywhere.

**Example prompt.** "make the price list the single source of truth; everything else reads from it"

**Avoid.** "add the new prices" — the same price copied into five files that drift apart.

## Property-Based Test

Card `12.png`.

**What it means.** A property-based test checks a rule against thousands of random inputs, not a few examples. AI writes the happy-path cases it expects to pass. The bugs hide in the rest.

**The idea.** Test the rule, not just the examples.

**You've met it.** Testing a lock with thousands of random keys, not just the three you own.

**When to use it.** When tests would be three hand-picked examples that pass. The card's result of the smart prompt: thousands of random inputs checked.

**Example prompt.** "add property-based tests: sorting twice equals sorting once, for any list"

**Avoid.** "write tests for the sort function" — three hand-picked examples that pass.
