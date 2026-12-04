# Code vocabulary

Twelve terms that turn AI slop into production code. Collected by Vineer ([@vineerpasam](https://x.com/vineerpasam)). Source: [the post](https://x.com/vineerpasam/status/2128536866387636702), Dec 3, 2026, 9:08 AM PT. Text: "I have been collecting the words that turn AI slop into production code."

Each section is a transcription of one card, in the order posted. The cards use British spelling. Nothing below adds a rule that is not on the card.

## Idempotent

Card: [01.png](../assets/2026-12-vineer-code-vocabulary/01.png)

**Meaning.** Idempotent means doing something twice has the same effect as doing it once. Networks fail, so requests get retried. Without it, a retry can charge someone twice. The idea: anything that can be retried must be safe to repeat.

**When to use.** Dumb result: "a retry charges the card twice." Smart result: "retried 3 times, charged once." You've met it: pressing a lift button five times still calls one lift.

**Example prompt phrase.** "make the payment endpoint idempotent with an idempotency key"

Replaces: "handle errors in the payment endpoint"

## Invariant

Card: [02.png](../assets/2026-12-vineer-code-vocabulary/02.png)

**Meaning.** An invariant is a rule that must always be true, no matter what happens. AI can't guess your unwritten rules. Name them, and it protects them. The idea: say what must never break, not just what to build.

**When to use.** Dumb result: "the total drifts away from the items." Smart result: "the bug is caught the moment it happens." You've met it: a chess board always has exactly one king of each colour.

**Example prompt phrase.** "invariant: total always equals the sum of item prices. assert it after every change"

Replaces: "update the order total"

## Tracer Bullet

Card: [03.png](../assets/2026-12-vineer-code-vocabulary/03.png)

**Meaning.** A tracer bullet is the thinnest version that works end to end, before anything is polished. AI loves building whole layers at once. They rarely fit together. The idea: connect the ends first, then fill in the middle.

**When to use.** Dumb result: "five half-built layers that don't connect." Smart result: "a thin path that works end to end." You've met it: a rough path through the whole house before decorating any room.

**Example prompt phrase.** "build a tracer bullet: one request from the button to the database and back, nothing else"

Replaces: "build the checkout feature"

## Deep Module

Card: [04.png](../assets/2026-12-vineer-code-vocabulary/04.png)

**Meaning.** A deep module has a tiny interface and hides a lot of work behind it. AI tends to split code into many shallow pieces you have to learn one by one. The idea: simple on the outside, powerful on the inside.

**When to use.** Dumb result: "20 tiny wrappers that each do almost nothing." Smart result: "one simple entry point." You've met it: a steering wheel hides the entire steering system.

**Example prompt phrase.** "make this a deep module: one small public function, all the complexity inside"

Replaces: "refactor this code"

## Seam

Card: [05.png](../assets/2026-12-vineer-code-vocabulary/05.png)

**Meaning.** A seam is a place where you can swap one part for another without editing the code around it. Without seams, AI-written code calls real services directly and can't be tested safely. The idea: leave a socket where you'll want to plug in something else.

**When to use.** Dumb result: "tests that call the real payment provider." Smart result: "fast tests, no real charges." You've met it: a wall socket lets you swap the lamp without rewiring the house.

**Example prompt phrase.** "add a seam so the payment client can be swapped for a fake in tests"

Replaces: "add tests for checkout"

## Guard Clause

Card: [06.png](../assets/2026-12-vineer-code-vocabulary/06.png)

**Meaning.** A guard clause checks for a bad case at the top and exits straight away. Without it, AI wraps the real logic in deeper and deeper conditions. The idea: deal with the bad cases first, so the main path stays simple.

**When to use.** Dumb result: "six levels of nested if statements." Smart result: "flat code that reads top to bottom." You've met it: a bouncer checks tickets at the door, not in the middle of the room.

**Example prompt phrase.** "use guard clauses: return early on invalid input"

Replaces: "validate the input"

## Blast Radius

Card: [07.png](../assets/2026-12-vineer-code-vocabulary/07.png)

**Meaning.** Blast radius is how much can break if a change goes wrong. AI happily "improves" code you never mentioned. Every extra file is extra risk. The idea: make the change as small as the problem.

**When to use.** Dumb result: "40 files changed, including ones you never mentioned." Smart result: "a small change you can actually review." You've met it: a fuse cuts power to one room, not the whole building.

**Example prompt phrase.** "keep the blast radius small: only touch the billing module"

Replaces: "fix the billing bug"

## Feature Flag

Card: [08.png](../assets/2026-12-vineer-code-vocabulary/08.png)

**Meaning.** A feature flag ships new code switched off, so you can turn it on later, for some users or all. Without one, a bad change means an emergency rollback. The idea: separate shipping code from turning it on.

**When to use.** Dumb result: "the old one is gone, with no way back." Smart result: "switch it on, or off again, without redeploying." You've met it: wiring a new room but leaving its light switch off until it's ready.

**Example prompt phrase.** "put the new checkout behind a feature flag, off by default"

Replaces: "replace the old checkout with the new one"

## Backoff with Jitter

Card: [09.png](../assets/2026-12-vineer-code-vocabulary/09.png)

**Meaning.** Backoff means waiting longer after each failure. Jitter adds randomness, so clients don't all retry at once. Without it, every client retries at the same second and knocks the server down again. The idea: when something is struggling, give it room to recover.

**When to use.** Dumb result: "retries instantly in a loop and hammers the server." Smart result: "waits longer each time, at random moments." You've met it: when a call won't connect, you wait before redialling.

**Example prompt phrase.** "retry with exponential backoff and jitter, max 5 attempts"

Replaces: "retry if the request fails"

## Golden Test

Card: [10.png](../assets/2026-12-vineer-code-vocabulary/10.png)

**Meaning.** A golden test saves known-good output and checks that future output still matches it. AI refactors can change behaviour in ways nobody notices until a customer does. The idea: freeze what "correct" looks like before you change anything.

**When to use.** Dumb result: "the output quietly changes." Smart result: "any change in output fails a test." You've met it: photographing a shelf before taking it apart, so you can rebuild it the same.

**Example prompt phrase.** "add golden tests for the report output before refactoring"

Replaces: "refactor the report generator"

## Single Source of Truth

Card: [11.png](../assets/2026-12-vineer-code-vocabulary/11.png)

**Meaning.** A single source of truth means each fact lives in exactly one place. AI copies values wherever they're needed. Copies drift, and then they disagree. The idea: one fact, one home.

**When to use.** Dumb result: "the same price copied into five files that drift apart." Smart result: "change it once, correct everywhere." You've met it: one shared calendar instead of everyone keeping their own copy.

**Example prompt phrase.** "make the price list the single source of truth; everything else reads from it"

Replaces: "add the new prices"

## Property-Based Test

Card: [12.png](../assets/2026-12-vineer-code-vocabulary/12.png)

**Meaning.** A property-based test checks a rule against thousands of random inputs, not a few examples. AI writes the happy-path cases it expects to pass. The bugs hide in the rest. The idea: test the rule, not just the examples.

**When to use.** Dumb result: "three hand-picked examples that pass." Smart result: "thousands of random inputs checked." You've met it: testing a lock with thousands of random keys, not just the three you own.

**Example prompt phrase.** "add property-based tests: sorting twice equals sorting once, for any list"

Replaces: "write tests for the sort function"
