---
id: FIXED
name: Checks and fixed text
scope: context · fixed strings that fill placeholders in P3, P7 and P8
status: approved by the designer
source: `index.html` (`PLAN_CHECK`, `DELIVERY_CHECK`, `CHECKS`, `CHECK_ASK`, and the P7 fill), tag `v1.0-class-submission`
---

# Checks and fixed text

**Designer sign-off:** these values are sent to the AI at generation time, inside the prompts. Treat a change here like a prompt change: review it word for word before it is used.

## Plan check (P3 `[PLAN CHECK]`)
```text
A strong plan says who does what and by when, uses a fact learned from the questions, and says what waits or stays out.
```

## Delivery check (P3 `[DELIVERY CHECK]`)
```text
Strong first words say what was decided, say what it means for this person, and ask or check in. An opening is a start, not the whole conversation.
```

## Benchmark scenario (P8 `[SCENARIO]`; used before and after the story)
**Two asks, one Friday**
```text
You lead an engineering team of five at a mid-sized software company. Two things are due Friday: a fix your biggest customer is waiting on, and the report your boss presents to leadership on Monday. Doing both well means someone works the weekend. Your boss asks what you are going to do.
```

The question the player sees:
```text
What will you do, and why? Write two or three sentences, the way you would say it to your boss.
```

### Second scenario (written, not used in v1.0)
Since Nov 27 the game uses the same scenario both times.

**Two weeks, two needs**
```text
You lead an engineering team of five at a mid-sized software company. A teammate asks for two weeks of quiet time to finish a certification that matters for their next role. In those same two weeks, a product launch will double the bug reports your team handles. Your boss leaves the call to you.
```

## P7 fixed values
| Placeholder | Value |
|---|---|
| `[LEVEL]` | 2 |
| `[CURRENT ROLE]` | new manager |
| `[NEXT ROLE]` | manager of managers |
| `[BOSS NAME AND ROLE from the world seed]` | Noor, Director of Customer Experience |
| `[NEXT LEVEL ASKS]` | Results come through other people's teams: choose and grow managers, split time and people across teams, let go of the work you were best at. |

## Retry line (added to any prompt on its second try)
```text
Reply with the JSON object only: no other text, no code fences.
```

Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.
