# Prompt library: The Leadership Game (v1.0)

Every AI prompt the game uses, and the design inputs sent with them, one file each. Documentation for the EDUC 565A submission. Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.

## How a call is built
1. Code takes the shared rules, then the step's prompt.
2. It fills each `[PLACEHOLDER]` from the world, the decision plan, the pattern notes, the story so far and the player's answers.
3. It sends the result to the model and checks that the reply is valid JSON, retrying once.
4. Code, not AI, then applies the rules that keep score: meter limits, wellbeing and the verdict.

## Prompts
| ID | Prompt | Scope | Runs | Model |
|---|---|---|---|---|
| SHARED | [Shared rules](shared/shared-rules.md) | shared (prepended to every prompt below) | Every AI call | n/a (part of every call) |
| P2A | [Scenario builder](game/p2a-scenario-builder.md) | game · per decision | Before each of the six decisions (6 calls a game) | Claude Sonnet 5.5 (tier `default`) |
| P2B | [Decision builder](game/p2b-decision-builder.md) | game · per decision | Right after the scenario builder, before each decision (6 calls a game) | Claude Sonnet 5.5 (tier `default`) |
| P3 | [Judge](game/p3-judge.md) | game · per decision (decisions 3–6) | After the player commits a written answer (4 calls a game) | Claude Sonnet 5.5 (tier `default`) |
| P4 | [Narrator](game/p4-narrator.md) | game · per decision | After each decision is judged (6 calls a game) | Claude Sonnet 5.5 (tier `default`) |
| P7 | [Readiness check-in](game/p7-readiness-check-in.md) | game · end of level | Once, after decision 6 and the player's own read (1 call a game) | Claude Sonnet 5.5 (tier `default`) |
| P8 | [Quick-check judge](assessment/p8-quick-check-judge.md) | assessment · benchmark (outside the story) | Twice a game: the benchmark before the story and the last check after it | Claude Haiku 5.5 (tier `quick`) |

About 25 AI calls make one game: 6 scenario, 6 decision, 4 judge, 6 narrator, 1 check-in, 2 quick checks.

There are no practice prompts. The practice minigames on the Skills page are marked "coming soon".

## Context: design inputs that need sign-off
| File | What it holds | Fills |
|---|---|---|
| [World seed](context/world-seed.md) | Premise, company, team, cast, pressures, what each audience watches | `[WORLD SEED]` in P2A, P2B, P7 |
| [Decision plan](context/decision-plan.md) | The six decisions: type, pattern, skills, cast, threads, tension | `[PLAN ENTRY]` in P2A, P2B |
| [Pattern notes](context/pattern-notes.md) | What pays off and what drags, per pattern | `[OUTCOME NOTES]` in P2B |
| [Checks and fixed text](context/checks-and-fixed-text.md) | Plan and delivery checks, the benchmark scenario, P7 fixed values | P3, P7, P8 |

## Sign-off at generation time
The designer approves, word for word, before anything is used with players:
- every prompt change (this folder's `shared/`, `game/` and `assessment/` files);
- every change to the world seed, decision plan, pattern notes or fixed check text (`context/`);
- new player-facing text written by code.

The designer also reviews sample runs in the game's run log (Designer view → Run log), because AI output varies from game to game.

## Scale
For what it would take to make the game replayable, extensible and customizable, see [`docs/scaling.md`](../docs/scaling.md).

## Layout
```text
prompts/
  README.md
  shared/shared-rules.md
  game/p2a-scenario-builder.md
  game/p2b-decision-builder.md
  game/p3-judge.md
  game/p4-narrator.md
  game/p7-readiness-check-in.md
  assessment/p8-quick-check-judge.md
  context/world-seed.md
  context/decision-plan.md
  context/pattern-notes.md
  context/checks-and-fixed-text.md
```
