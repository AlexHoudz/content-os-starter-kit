# Setup Guide

## Goal
Get one working content workflow running fast.

By the end, your agent should be able to:
- scout relevant signals,
- suggest 3 angles,
- draft one post,
- edit that post in your style.

## The fastest path
If you want to avoid starting from empty files:
1. pick one niche
2. pick one platform
3. copy `example-setups/non-dev-founder-linkedin/` into `templates/`
4. replace the obvious placeholders with your own details
5. run `prompts/bootstrap-setup-prompt.md`
6. then run `prompts/first-run-prompt.md`

## Step 1. Pick one niche
Do not start broad.

Good:
- AI agents for non-dev founders
- GTM for small B2B teams
- restaurant automation
- indie maker tools

Bad:
- business
- startups
- technology
- productivity

## Step 2. Pick one platform
Choose one first.

Examples:
- LinkedIn
- X
- newsletter

Do not optimize for all three at once.

## Step 3. Add your voice files
Fill in the files in `templates/`:
- `VOICE.md`
- `DO_NOT_SAY.md`
- `EXAMPLES.md`
- `POST_SCORECARD.md`

You do not need a perfect brand book.
You need enough signal for your agent to stop sounding generic.

If you are stuck, start from `example-setups/non-dev-founder-linkedin/` and adapt.

## Step 4. Add sources
Open `templates/SOURCES.md` and list:
- people you follow
- newsletters
- websites
- communities
- recurring themes

The scout is only as good as the source list.

## Step 5. Validate before you draft
Run `prompts/bootstrap-setup-prompt.md` first.
This should force the agent to ask for only the smallest missing batch.

Then run `prompts/setup-checklist.md` if you want a stricter pass.

## Step 6. Start with one simple loop
Use this sequence:
1. run `news-scout`
2. pick one angle
3. run `post-drafter`
4. run `post-editor`
5. save any useful feedback back into your templates

If your agent does not expose skill names directly, paste `prompts/first-run-prompt.md` instead.

## Step 7. Review the result honestly
Ask:
- does this sound like me?
- is this saying something real?
- would I actually post it?
- what part feels generic?

## Step 8. Tighten, do not expand
If the output is weak:
- improve your voice file
- improve your source file
- improve your examples

Do not add 20 more prompts.

## Minimum viable inputs
You can start with:
- 3 to 5 good past posts
- 5 bad patterns to avoid
- 5 to 10 trusted sources
- 1 audience
- 1 platform

## If you only have 10 minutes
Fill only these:
- `templates/VOICE.md`: who you are, audience, tone, 5 good / 5 bad notes
- `templates/DO_NOT_SAY.md`: ban list + 3 structural bans
- `templates/SOURCES.md`: 5 sources + 3 themes + 3 things to ignore
- `templates/EXAMPLES.md`: 3 good posts + 1 bad post

Then run:
1. `prompts/bootstrap-setup-prompt.md`
2. `prompts/first-run-prompt.md`

## Hard rule
If the agent sounds like a generic AI writer, stop and fix the voice inputs before doing anything else.
