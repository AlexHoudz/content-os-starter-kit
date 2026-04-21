# content-os-starter-kit

> A forkable content system for people who want their agent to find signals, draft in their voice, and stop sounding like generic AI.

> [!NOTE]
> v0.1. Expect rough edges. Tested live in workshops, public polish is in progress.

This repo is for builders, founders, consultants, and creators who want a simple content loop they can actually reuse.

Not a prompt dump.
Not autoposting.
Not LinkedIn growth theatre.

It is a small markdown-first operating system for content.

## Works with
- OpenClaw
- Claude Code
- Cursor
- any agent runtime that reads markdown skills

## What you get
- a `news-scout` skill to find angles worth talking about
- a `voice-memory` skill to store how you actually sound
- a `post-drafter` skill to turn one angle into one draft
- a `post-editor` skill to cut generic AI language before publishing
- templates, examples, prompts, and workshop files so people can personalize it fast

## Who this is for
- founders building a personal brand
- solo operators
- consultants
- creators with a niche
- workshop participants who want something practical they can take home

## Who this is not for
- people looking for autoposting
- people trying to automate taste away
- people who want a polished SaaS instead of a forkable system

## 15-minute setup
1. Duplicate this repo.
2. Pick one niche and one platform only.
3. Choose your start mode:
   - fastest: copy `example-setups/non-dev-founder-linkedin/` into `templates/` and adapt it
   - blank-slate: fill `templates/VOICE.md`, `templates/DO_NOT_SAY.md`, `templates/SOURCES.md`, and `templates/EXAMPLES.md`
4. Read `setup-guide.md`.
5. Paste `prompts/bootstrap-setup-prompt.md` into your agent.
6. Then run `prompts/first-run-prompt.md`.

If this takes more than 30 minutes to personalize, it is too heavy.

## Lowest-friction workshop path
If you are running this live and want to avoid blank-page paralysis:
1. copy `example-setups/non-dev-founder-linkedin/` into `templates/`
2. replace the obvious parts with your own niche, audience, examples, and bans
3. run `prompts/bootstrap-setup-prompt.md`
4. run `prompts/first-run-prompt.md`
5. edit one post and stop

## Fast start
1. add 3 to 5 past posts
2. add 5 to 10 sources
3. run one scout
4. pick one angle
5. draft one post
6. edit once and stop

## Core loop
The whole system is built around one simple loop:

`scout -> choose one angle -> draft -> edit`

Not idea sprawl.
Not 20 variants.
Just one strong repeatable workflow.

## Repo map
```text
content-os-starter-kit/
  skills/
    news-scout/
    voice-memory/
    post-drafter/
    post-editor/
  templates/
    VOICE.md
    DO_NOT_SAY.md
    SOURCES.md
    EXAMPLES.md
    POST_SCORECARD.md
  example-setups/
    non-dev-founder-linkedin/
  example-workflows/
    daily-content-loop.md
    sample-niche-ai-agents.md
  examples/
    example-news-scout-output.md
    example-approved-angle.md
    example-generic-vs-edited.md
  prompts/
    bootstrap-setup-prompt.md
    setup-checklist.md
    first-run-prompt.md
  workshop/
    runbook.md
  references/
    audience-template.md
    brand-voice-template.md
    content-goals-template.md
  assets/
    input-brief-template.md
    output-style-examples.md
  dist/
    *.skill
  setup-guide.md
```

## The 4 skills
### `news-scout`
Find signals worth talking about and reduce them to a few real angles.

### `voice-memory`
Turn past posts, patterns, and preferences into a reusable voice file.

### `post-drafter`
Take one angle and turn it into a real post draft in your tone.

### `post-editor`
Catch generic AI writing and tighten the draft before publishing.

## Open these first
- `setup-guide.md`
- `prompts/bootstrap-setup-prompt.md`
- `prompts/first-run-prompt.md`
- `example-setups/non-dev-founder-linkedin/`
- `example-workflows/daily-content-loop.md`
- `examples/example-news-scout-output.md`
- `examples/example-approved-angle.md`
- `examples/example-generic-vs-edited.md`

## If the output still sounds generic
Fix the inputs before touching the prompts:
1. strengthen `templates/EXAMPLES.md`
2. tighten `templates/DO_NOT_SAY.md`
3. cut weak sources from `templates/SOURCES.md`

Weak inputs create generic outputs.
Better prompts do not save weak taste.

## Workshop path
For a live session, keep it brutally simple:
1. start from the example setup if people freeze on blank files
2. customize the template files
3. run one news scout
4. pick one angle
5. draft one post
6. edit once and stop

## Packaged skills
Ready-to-share `.skill` packages are in `dist/`.

## Recommended public repo name
`content-os-starter-kit`

## License
MIT
