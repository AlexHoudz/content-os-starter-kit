# Setup Guide

## Goal
Get one working content workflow running fast.

By the end, your agent should be able to:
- scout relevant signals,
- suggest 3 angles,
- draft one post,
- edit that post in your style.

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

## Step 4. Add sources
Open `templates/SOURCES.md` and list:
- people you follow
- newsletters
- websites
- communities
- recurring themes

The scout is only as good as the source list.

## Step 5. Start with one simple loop
Use this sequence:
1. run `news-scout`
2. pick one angle
3. run `post-drafter`
4. run `post-editor`
5. save any useful feedback back into your templates

## Step 6. Review the result honestly
Ask:
- does this sound like me?
- is this saying something real?
- would I actually post it?
- what part feels generic?

## Step 7. Tighten, do not expand
If the output is weak:
- improve your voice file
- improve your source file
- improve your examples

Do not add 20 more prompts.

## Minimum viable inputs
You can start with:
- 5 good past posts
- 5 bad patterns to avoid
- 10 trusted sources
- 1 audience
- 1 platform

## Hard rule
If the agent sounds like a generic AI writer, stop and fix the voice inputs before doing anything else.
