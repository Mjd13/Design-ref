# Source

Vendored from [scrolltide/ai-studio-skill](https://github.com/scrolltide/ai-studio-skill) at commit [`c8f31ea93ee21ffc1531f7acdcc9a76d9775f062`](https://github.com/scrolltide/ai-studio-skill/commit/c8f31ea93ee21ffc1531f7acdcc9a76d9775f062).

Author: [Scrolltide](https://github.com/scrolltide).

Shared by Himanshu Hingorani ([@himanshubuildss](https://x.com/himanshubuildss)) on Dec 3, 2026: [the post](https://x.com/himanshubuildss/status/2128584207916212415).

## What is included

[LICENSE](LICENSE) covers two bodies of work.

The skill itself is MIT: [SKILL.md](SKILL.md), [house-style.md](house-style.md), [checks.md](checks.md), [handoff.md](handoff.md), [patterns/](patterns/INDEX.md), [scripts/scrollshot.mjs](scripts/scrollshot.mjs), and [library/INDEX.md](library/INDEX.md). Copyright (c) 2026 Scrolltide. The MIT notice in LICENSE is part of this copy.

The nine library build prompts (`library/*.md` other than `INDEX.md`) and the assets they download are not included. Scrolltide's license allows those builds for your own sites and for client work. It does not allow redistributing them as templates, prompts, or part of another library.

## Install the builds from upstream

Claude Code, as a plugin:

```
/plugin marketplace add scrolltide/ai-studio-skill
/plugin install ai-studio@scrolltide
```

By hand, from that commit: copy `skills/scrolltide-ai-studio` into `~/.claude/skills/` (every project) or `.claude/skills/` (one project).

Claude.ai and the desktop app: download [scrolltide-ai-studio.zip](https://github.com/scrolltide/ai-studio-skill/releases/latest/download/scrolltide-ai-studio.zip), then Customize → Skills → Upload a skill. Code execution needs to be on.

Checkpoint screenshots need Playwright once per project:

```
npm i -D playwright && npx playwright install chromium
```
