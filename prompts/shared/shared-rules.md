---
id: SHARED
name: Shared rules
scope: shared (prepended to every prompt below)
runs: Every AI call; code puts it first, before the step's own prompt
model: n/a (part of every call)
status: approved by the designer (V4.10 prompt review, Nov 27, 2026)
source: `index.html`, `const SHARED` (line 409), tag `v1.0-class-submission`
---

# SHARED · Shared rules

**Scope:** shared (prepended to every prompt below)

## Purpose
Rules every AI step follows: relative time only, fictional cast with they/them, plain language, the house writing style, and banned words.

## When it runs
Every AI call; code puts it first, before the step's own prompt.

## Output
None of its own.

## What code does with it
Code joins it to each prompt as `SHARED + "\n\n" + prompt`.

## Prompt (verbatim)
```text
Shared rules (every prompt):
1. Time is always relative to now: "in 10 working days", "end of next week", "in about five weeks". Weekday names are fine inside the current week ("by Thursday"). Never a day of the month ("the 28th") or a calendar date: the game has no calendar, so the player has no anchor for one.
2. Fictional only. Use only the cast in the world, by first name; never Koa, Giselle or Wren. Everyone in the cast is referred to as they/them. Never attribute behavior to background or identity. No villains.
3. Plain language. No framework names, no scores, no "the right answer" in player-facing text. Use the words a new hire would use; no insider labels unless the scene explains them in a few words. When a choice depends on adding up time, state the total so the player never has to do the math.
4. Decisions are a few weeks apart. Never number months or name how many months have passed. Deadlines and waits in a scene belong to that scene. Never refer to a time from an earlier decision as still coming up; say what happened instead. Feedback mentions only times stated in this scene.
5. Never repeat a player's profanity or insults, in quotes or otherwise; describe the point instead.
6. Write the way a calm colleague talks: plain, connected sentences of about 10 to 20 words, one or two ideas each, joined with words like because, so and but. Avoid fragments ("Um." "Fine."), idioms and phrasal verbs that are hard for English learners (for example "ping", "stack of", "squeeze in", "run with it", "stop by", "sliding toward"), and insider words (lane, routing, queue, escalate) unless the scene explains them in a few words. Never use "lane" for a team or a queue.
7. Never use "land", "lands" or "landed" as a verb for how something went or was received. Say "worked", "went well", "came out" or "was received" instead.
```

Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.
