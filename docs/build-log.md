# Build log

How The Leadership Game was built: what AI produced, what Giselle decided, and how it was checked. Raw material for the proposal's AI-use section, not submission text.

## Release summary
- **Released:** Nov 27, 2026, tag `v1.0-class-submission` (V4.10). Play at https://gtran16.github.io/LDAI-leadership-game-prototype/
- **The game:** six decisions with a 2-1-3 support fade, a self-check checklist, a readiness check-in, a benchmark before and after, and a 1:1 sheet for the player's manager.
- **AI in the game:** 7 prompts, about 25 calls a game, about $0.55 a game. Claude Sonnet 5.5 runs five steps and Claude Haiku 5.5 runs the quick check.
- **AI in the build:** Claude (Opus 5.5 and Sonnet 5.5) in claude.ai, Nov 16–21; Claude Code (Opus 5.5), Nov 27–30.
- **Human in the loop:** Giselle approved every prompt and every piece of new player-facing text word for word before it went live (her rule since Nov 17–18).
- **Checks at release:** 71 unit tests, a full game at two screen widths, 23 QA tests and an accessibility audit, all passing; one live game; 4 rounds of playtests.
- **Still open:** a screen reader pass, testers with disabilities, two unverified citations (Covey, Reinertsen), and Giselle's spot-check of P8 marks.

## Build log by date

| Date · version · tool | What AI produced | What Giselle decided or changed | How it was checked |
|---|---|---|---|
| **Nov 16** · planning · claude.ai | A project tracker, a rubric map and a first APA reference list. | Set the hours, reading tiers and a close-out after each session. | Citations checked against the PDFs; the rest went on a to-verify list. |
| **Nov 16** · concept | Skill clusters, meters and levels; practitioner sources (SBI, GROW, Leadership Pipeline, Katz, Competing Values). | One outcome: articulating tradeoffs. No style labels, no win/lose scoring. Added a seventh skill from her own notes. | A good-cop/bad-cop review led to scope cuts. |
| **Nov 16–17** · V1 sketch | Clickable screens: decision flow, skill cards, practice, How to play, How it's made. | Set the structure; asked for a UX rebuild, then a game look. | Design reference only. |
| **Nov 17** · first prompts | Six prompts, the Tidewell world, and 26 captured test runs. | Redlined every prompt; adopted Tidewell; gave practice its own fields. | Reviewed the runs; prompts tested one at a time through subagents. |
| **Nov 17–18** · prompt review | Revised judge and practice prompts. | Caught unfair judging and unwinnable practice. Set the rule: every prompt change shown word for word before use. | Each fix re-run before adoption. |
| **Nov 18** · V2 live game | A live 15-decision game: scene split into two calls, meter limits in code, prefetching, the check-in prompt. | Approved 15 decision patterns; chose spend-and-restore meters; cut promise tracking. Played all 15. | Headless test with stubbed AI. A function named `top` froze real browsers; fixed and made a standing name check. |
| **Nov 18** · tuning | 10 decisions in three chapters, pick-or-write, shorter scenes. | Cut 15 to 10: too much reading, too repetitive. | Headless play-through of all 10. |
| **Nov 19–20** · V3, playtest 1 | One merged page, a Playwright smoke test, a change log from her notes, an audit of story against meters. | Wrote the notes; made the cast they/them; renamed "review" to "check-in"; signed off Level 2 content. | Smoke test 28/28; prompt changes reviewed word for word. |
| **Nov 20** · evaluation | A before-and-after quick check (P8) and a trail of the player's own answers. | Put evaluation inside the game so it can't be skipped. Approved P8. | P8 reviewed before use. |
| **Nov 20–21** · V4 refocus | 5 decisions with fading support, a help drawer, sentence frames, a worked example. A prompt batch held behind a switch. | Set "focus" as the theme; held the batch for review. | Not live until approved (done Nov 27). |
| **Nov 27** · repo and models · Claude Code | The GitHub repo; smoke, unit and QA tests; a model right-sizing note. | Used her existing repo, made it public; approved the model split. | `npm test`; live calls on both models. |
| **Nov 27** · playtest 2 | 29 notes turned into changes: six decisions, Northfield, a new intro, help panel, debrief and benchmark. | Required every note fixed before the freeze; picked the sixth decision and the benchmark. | Smoke test and screenshots of every screen. |
| **Nov 27** · prompts A–C | Three batches of prompt changes, each shown current versus proposed. | Reviewed and approved each batch. | Approved before going live. |
| **Nov 27** · look and feel | Three branding directions, then an "office desk" look in two palettes, as mockups. | Rejected the first three; chose the desk; asked for intentional fonts. | Screens at two widths; AA contrast on every color pair. |
| **Nov 27** · playtest 3 and learning design | Completeness read fixed; separate plan and delivery checks; a 2-1-3 support fade; "Ready now" tied to written checks. | Set the 80% bar; chose 2-1-3 over 2-2-3; no labels like "overconfident". | Unit tests on the read, the verdict and the fade. |
| **Nov 27** · How it's made and 1:1 sheet | A rewritten How it's made page with APA sources; a one-page 1:1 sheet with no game names. | Required APA and the Kirkpatrick Level 2 versus 3 statement; questions first on the sheet. | References checked against the syllabi; the smoke test fails on any game name or a second page. |
| **Nov 27** · hosting | A Cloudflare Worker relay: origin check, a 125-call daily cap, the key kept as a secret. | Created the API key ($10, no auto-reload) and entered it herself. | End-to-end check on GitHub Pages. |
| **Nov 27** · final playtest | Reproduced the decision 1 failure: replies hit a 4,096-token cap; raised it to 8,192. | Found the failure; raised that accessibility hadn't been tested. | A live run to decision 1. |
| **Nov 27** · run-log review | Meter fixes: no double charges, boss moves both ways, business starts at 6; the narrator sees only the player's own plan; narrator to Sonnet. | Approved the boss and multi-step prompt rules word for word. | Unit tests for each rule. |
| **Nov 27** · V4.10 | A checklist instead of the rating; frames in D4–5; "Last time" and "You fixed it"; a three-card check-in; the benchmark after the story. | Chose the checklist; frames in 4–5 with D6 free; the check-in order. | Unit 71, smoke, QA 23; one live game, 25 calls, no errors. |
| **Nov 27** · prompt-wide review | Unused outputs cut, rules matched across prompts (6,205 → 5,804 words). | Approved every edit word for word. | Each prompt run once, old and new, through subagents. |
| **Nov 27** · release | An accessibility audit and 3 fixes; docs, diagrams and screenshots updated; the tag. | Called the release. | All tests passing at the tag. |
| **Nov 30** · documentation | A prompt library (raw prompts, world seed, decisions, patterns), the proposal handoff, a plan for the proper build. | Asked for raw files without commentary; set her scaling model (4 levels, generic patterns, world seeds). | Prompt files checked against the game word for word. |

## Open checks
1. "V1 = sketch, V2 = first live game" is inferred from the Nov 19 change log.
2. Nothing is on record for Nov 22–26.
3. The model behind the claude.ai artifact's built-in AI isn't recorded.
