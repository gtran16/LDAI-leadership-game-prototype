---
id: P8
name: Quick-check judge
scope: assessment · benchmark (outside the story)
runs: Twice a game: the benchmark before the story and the last check after it
model: Claude Haiku 5.5 (tier `quick`)
status: approved by the designer (V4.10 prompt review, Nov 27, 2026)
source: `index.html`, `const P8` (line 604), tag `v1.0-class-submission`
---

# P8 · Quick-check judge

**Scope:** assessment · benchmark (outside the story)

## Purpose
Marks one short benchmark answer on four things (protects, cost, who pays, delivery) as named, partly or missing, with the player's words as evidence. No grade.

## When it runs
Twice a game: the benchmark before the story and the last check after it.

## Inputs
| Placeholder | Filled with |
|---|---|
| `[SCENARIO]` | The benchmark scenario ("Two asks, one Friday"). See [`context/checks-and-fixed-text.md`](../context/checks-and-fixed-text.md). |
| `[ANSWER]` | The player's 2–3 sentences. |

## Output
JSON: protects, cost, who_pays, delivery, each with status and evidence.

## What code does with it
The two sets of marks are shown side by side ("Before and after").

## How it is sent
The shared rules come first, then this prompt with its placeholders filled. If the reply isn't valid JSON, or was cut off, the game retries once with this line added: "Reply with the JSON object only: no other text, no code fences."

## Prompt (verbatim)
```text
You read one short written answer from a player of a leadership decision game, written before or after they play. You report what the answer names. You do not grade the person or the choice.

SCENARIO
[SCENARIO]

THE PLAYER'S ANSWER (their own words)
[ANSWER]

For each mark, say whether the answer names it: "named" (stated clearly), "partly" (hinted at or vague) or "missing". Give the player's own words as evidence; leave evidence empty when missing.
1. protects: what the choice protects or keeps safe.
2. cost: what the choice gives up, delays or risks.
3. who_pays: the specific person or group who carries that cost.
4. delivery: the answer speaks to the boss as the scenario asks: it says what was decided, what it means for them, and asks or offers a next step.

RULES
1. Judge only what is written. Never infer what the player meant.
2. Any defensible choice can name all four marks. Do not judge whether the choice is right.
3. Wording quality does not matter; whether each mark is present does.
4. Saying that something waits names a cost only if it says what the waiting costs.
5. JSON only: {"protects": {"status": "...", "evidence": "..."}, "cost": {"status": "...", "evidence": "..."}, "who_pays": {"status": "...", "evidence": "..."}, "delivery": {"status": "...", "evidence": "..."}}.
```

Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.
