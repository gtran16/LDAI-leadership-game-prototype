# Scaling the game: replayable, extensible, customizable

What one game is made of today, and what it would take to grow it. Written Nov 30, 2026, after the v1.0 release. The prompts and design inputs themselves are in [`prompts/`](../prompts/README.md).

## 1. What one game is made of (v1.0)

| Layer | What it is | Size today | Who makes it | Sign-off |
|---|---|---|---|---|
| Prompts | 7 instructions: shared rules, scenario builder, decision builder, judge, narrator, check-in, quick check | about 5,800 words | Designer with AI, approved word for word | Every change |
| World seed | Company, team, player, cast (3 reports, a boss, a peer), pressures, what each audience watches | 1 world | Designer with AI | Every change |
| Decision plan | One entry per decision: type, pattern, lead and support skills, subskills, cast, threads, tension | 6 decisions, chosen from 10 written | Designer | Every change |
| Pattern notes | What pays off and what drags, per pattern | 13 written, 6 used | Designer | Every change |
| Fixed checks | Plan check, delivery check, benchmark scenario, P7 values | 2 checks, 2 scenarios (1 used) | Designer | Every change |
| Live AI output | Memos, questions, options, openings, debriefs, the check-in, benchmark marks | about 25 calls a game, new every game | AI at play time | Sampled through the run log |
| Rules in code | Meter limits, wellbeing, verdict, since-last limits, checklist read, support fade | about 70 unit tests | Code | Through tests |
| Fixed screens and text | Intro, Skills page, worked examples, help panel, 1:1 sheet questions, How it's made | about 10 blocks of text | Designer with AI | Every change |

**About 7,500 words of designed content** (prompts plus inputs) drive one game, and the AI writes the rest live.

## 2. Replay today: what changes, what doesn't

| Changes every game | Fixed every game |
|---|---|
| The scene wording, the four questions and answers, the hidden fact | The company, the cast and the premise |
| The options and their openings (D1–3 shown, D4–6 hidden) | The six decision types and their order |
| The story, which follows from your own plans | The patterns (what pays off and drags) |
| The debriefs and the check-in | The benchmark scenario |
| Meter paths and the verdict | The skills practiced: plan, tradeoff, delivery |

A second game feels different in wording and consequences, but it's the same six situations at the same company. That's enough for a practice rerun, not enough for a library.

## 3. Three kinds of scale

### Replayable: more variety in the same world
- **What it means:** a player can play several times and meet different situations.
- **What it takes:**
  - More decision plans per type. There are 10 written today and the game uses 6. A pool of about 3 per decision slot, drawn at random, gives 729 combinations of the same six slots.
  - More benchmark scenarios. The second one is already written. Rotate them, or pair them, before and after.
  - Random cast details per run (who is stuck, who covers), drawn from the world seed.
- **Code:** small. Pick from a pool instead of the fixed list (`pickN` in `index.html`), and record which pool items each run used.
- **Sign-off:** each new decision plan and pattern, about 150–300 words each.

### Extensible: more levels, skills and paths
- **What it means:**
  - Level 1 (individual contributor to new lead) and Level 3 (manager of managers), not only Level 2.
  - More skills than plan, tradeoff and delivery.
  - Longer or shorter games.
- **What it takes, per level:**
  - A world seed (or a later chapter of the same one).
  - 6+ decision plans with patterns.
  - "Next level asks" text, a role pair (current → next) and the boss's name.
  - A benchmark scenario.
  - Skills page content and worked examples for any new skill.
- **Code:** medium. Several values are hard-coded for Level 2 and need to become data:

  | Hard-coded today | Where |
  |---|---|
  | `NDEC = 6` and the 2-1-3 band schedule (`band`, `stageWrites`, frames in D4–5) | `index.html` |
  | The P7 fill: level "2", "new manager" → "manager of managers", "Noor, Director of Customer Experience", next-level asks | `fillP7` |
  | `PREMISE` and the starting meters (`START`) | `index.html` |
  | The three skills and their checks (`PLAN_CHECK`, `DELIVERY_CHECK`, the checklist items `TICKS`) | `index.html` |
  | Skills page, help panel and worked examples (`SKL`, `HELP`) | `index.html` |
  | 1:1 sheet questions and support lines (`sheetData`) | `index.html` |
  | Cast names in fixed text (about 50 places name Noor, Remi, Northfield and so on) | `index.html` |

- **Sign-off:** a full level is roughly a world seed, plus 6 plans, plus 6 patterns, plus a benchmark, plus page text: about 3,000–4,000 words, reviewed before use.

### Customizable: someone else's context
- **What it means:** an organization or facilitator runs it for their own setting, such as a hospital, a retail chain or a nonprofit, with their own roles and language.
- **What it takes:**
  - A world seed authoring kit: a template with every field, rules (fictional names, they/them, no employer materials, relative time) and a checklist.
  - Decision plans written against the same pattern library, so outcomes stay grounded.
  - A designer review step built into the tool, not just a habit: a draft → approved state for every world, plan and pattern, with nothing live until approved.
  - Possibly custom checks, such as a company's own feedback model, as a later option.
- **Code:** larger. Content has to live outside the code (files or a database), with versions, an approval state, and a loader that checks a world is complete before it can run.
- **Guardrails:** the rules that keep it safe have to travel with every custom world. That covers the fictional-only rule, no real names, the prompt review gate, cost caps, and accessibility checks on any new text.

## 4. The kit: what a new world or level needs

1. World seed: company, team, player, cast with roles and growth edges, pressures, and what each audience watches.
2. Premise: 2–3 sentences.
3. Decision plans: 6, one per slot, each with type, pattern, skills, cast, threads and tension.
4. Pattern notes for each pattern used: what pays off and what drags.
5. A benchmark scenario, plus a matched second one for rotation.
6. Level values: current role, next role, the boss's name and role, next-level asks.
7. Skill content for any new skill: what good looks like, frames, two worked examples, and the check text.
8. 1:1 sheet questions and support lines, if the skills change.
9. Sign-off record: who approved each item, and when.

Everything in 1–6 already has a file in [`prompts/context/`](../prompts/context/) to copy from.

## 5. Cost and review load as it grows

- **Play cost:** about $0.55 a game on the current models (25 calls). This doesn't change with more content. It changes with game length and model choice; open-weight models on rented servers are the planned way to lower it.
- **Review cost:** the real limit. Every new world, plan and pattern needs a designer's word-for-word review, plus sample runs. A level is a few hours of review, not minutes.
- **Testing:** each new world needs canned replies for the automated tests, and a few live runs through `claude -p`, not the game's API key.

## 6. What the export turned up
- **The world seed causes the "lane" problem.** The company pressures say the team must staff "a dedicated support lane" for Northfield. The shared rules ban "lane", but the AI copies the world seed, so it keeps appearing. The fix is in the content (rename it "a dedicated support group"), not another rule.
- **The world seed also says "lands"** ("the help desk move lands on time"), the other banned word.
- **Lesson for scale:** the inputs need the same review as the prompts, because the AI copies their wording. A content linter that checks every world seed and plan against the shared rules' banned words would catch this automatically.

## 7. Where this goes
This prototype is frozen at `v1.0-class-submission`. The proper build (`gtran16/leadership-game-app`) is where content moves out of the code. Its plan already puts prompts and world data in their own files, which is the first step toward all three kinds of scale.
