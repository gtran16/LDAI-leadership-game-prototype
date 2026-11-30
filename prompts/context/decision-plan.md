---
id: PLAN
name: Decision plan
scope: context · fills [PLAN ENTRY] in P2A and P2B
status: approved by the designer
source: `index.html`, `WORLD_DATA.decisions` after the V4 selection (old 1, 2, 3, 4, 5, 10, renumbered 1–6), tag `v1.0-class-submission`
---

# Decision plan: the six decisions

**Designer sign-off:** these values are sent to the AI at generation time, inside the prompts. Treat a change here like a prompt change: review it word for word before it is used.

Each entry is sent with its band: decisions 1–2 `options` (pick everything), decision 3 `mix` (pick the plan, write the rest), decisions 4–6 `text` (write everything).

## Decision 1 · Triage · Capacity squeeze
Lead skill: Prioritization. Band: options.

```json
{
  "n": 1,
  "type": "Triage",
  "pattern": "Capacity squeeze",
  "lead_skill": "Prioritization",
  "support_skill": "Business communication and influence",
  "subskills": [
    "Sort",
    "Read capacity",
    "Give a clear update"
  ],
  "cast": [
    "Noor",
    "Remi"
  ],
  "recovery": false,
  "threads": null,
  "tension": "Saying yes to the Northfield lane Noor is counting on versus protecting a team that is already at full capacity."
}
```

## Decision 2 · Handoff · Fuzzy handoff
Lead skill: Delegation and accountability. Band: options.

```json
{
  "n": 2,
  "type": "Handoff",
  "pattern": "Fuzzy handoff",
  "lead_skill": "Delegation and accountability",
  "support_skill": "Coaching and development",
  "subskills": [
    "Define the handoff",
    "Match task to person",
    "Check in"
  ],
  "cast": [
    "Remi",
    "Noor"
  ],
  "recovery": false,
  "threads": {
    "echoes": 1,
    "carries_forward": "Cleo still carries their old escalation queue from before the promotion, and the Northfield lane needs that time. Whether Cleo keeps the queue, splits it, or hands it to Remi with a written playbook comes back later."
  },
  "tension": "Keeping the escalation queue yourself, because you know it best and it feels faster, versus handing it to Remi and building a team where more than one person can handle escalations."
}
```

## Decision 3 · Growth · Stuck and quiet
Lead skill: Coaching and development. Band: mix.

```json
{
  "n": 3,
  "type": "Growth",
  "pattern": "Stuck and quiet",
  "lead_skill": "Coaching and development",
  "support_skill": "Prioritization",
  "subskills": [
    "Explore reality",
    "Generate options",
    "Agree the next step"
  ],
  "cast": [
    "Jan",
    "Noor"
  ],
  "recovery": false,
  "threads": {
    "echoes": 1,
    "carries_forward": "The Northfield routing rules Jan is building are a week from due and they have not mentioned being stuck; how Cleo handles it shapes whether Jan asks for help next time."
  },
  "tension": "Hitting the Northfield launch date by stepping in versus giving Jan the time and coaching to solve it themselves."
}
```

## Decision 4 · Stakeholder · Competing ask
Lead skill: Business communication and influence. Band: text.

```json
{
  "n": 4,
  "type": "Stakeholder",
  "pattern": "Competing ask",
  "lead_skill": "Business communication and influence",
  "support_skill": "Prioritization",
  "subskills": [
    "Make a case",
    "Read the audience",
    "Renegotiate"
  ],
  "cast": [
    "Teo",
    "Ravi"
  ],
  "recovery": true,
  "threads": {
    "echoes": 1,
    "carries_forward": "Teo asks to put Ravi on Northfield launch calls for two weeks because clinics love them; the answer sets the pattern for how Teo asks for Cleo's people."
  },
  "tension": "Giving the launch Ravi's real strength with upset callers versus keeping the phone queue covered for the other 3,000 clinics.",
  "recovery_intro": "New: you can step away. Sometimes the best move is to pause, gather facts or sleep on it before you decide.",
  "designer_note": "Designer note, never story text: Teo is a peer, so their ask is a request, and Ravi's time is the player's call. The scene ends before the player has talked to anyone; the likely first conversation is with Ravi."
}
```

## Decision 5 · Handoff · Missed again
Lead skill: Delegation and accountability. Band: text.

```json
{
  "n": 5,
  "type": "Handoff",
  "pattern": "Missed again",
  "lead_skill": "Delegation and accountability",
  "support_skill": "Hard conversations",
  "subskills": [
    "Follow up on a miss",
    "Take it back or not",
    "Describe without blame"
  ],
  "cast": [
    "Ravi",
    "Remi"
  ],
  "recovery": true,
  "threads": {
    "echoes": 4,
    "carries_forward": "Ravi agreed to follow up with 12 Northfield clinics by Friday and missed it, the second missed follow-up this quarter; Remi quietly picked up the calls both times."
  },
  "tension": "Keeping Ravi's confidence and goodwill after a stretch on launch calls versus holding a clear line on commitments so Remi stops absorbing their work."
}
```

## Decision 6 · Stakeholder · Bad news
Lead skill: Business communication and influence. Band: text.

```json
{
  "n": 6,
  "type": "Stakeholder",
  "pattern": "Bad news",
  "lead_skill": "Business communication and influence",
  "support_skill": "Prioritization",
  "subskills": [
    "Say bad news early",
    "Escalate with judgment",
    "Read the audience"
  ],
  "cast": [
    "Noor",
    "Teo",
    "Remi"
  ],
  "recovery": true,
  "threads": {
    "echoes": 1,
    "carries_forward": "Two months before Northfield's renewal, training for its 8 new clinics has slipped two weeks; Teo promised them it would be done by the end of next week and Noor has not heard yet. The Northfield relationship from the first decision and Teo's habit of promising on the team's behalf both meet here."
  },
  "tension": "Telling Noor now and risking the team's reputation versus a few days to recover the date quietly with Remi's help."
}
```

Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.
