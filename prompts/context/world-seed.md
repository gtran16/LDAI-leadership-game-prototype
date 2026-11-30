---
id: WORLD
name: World seed
scope: context · fills [WORLD SEED] in P2A, P2B and P7
status: approved by the designer
source: `index.html`, `WORLD_DATA.world` and `PREMISE`, tag `v1.0-class-submission`
---

# World seed

**Designer sign-off:** these values are sent to the AI at generation time, inside the prompts. Treat a change here like a prompt change: review it word for word before it is used.

## Premise (opens the story log)
```text
You're Cleo, three months into managing the customer support team at Tidewell, a 650-person company that makes clinic scheduling software. Six people report to you, and until recently you sat beside them. This year Tidewell is signing its first hospital networks and moving every team onto a new help desk, and nobody is hiring.
```

## company
```json
{
  "name": "Tidewell",
  "industry": "clinic scheduling software",
  "size": "650 people",
  "stage": "growth stage, eight years old, about 3,000 small and mid-sized clinics as customers, now signing its first hospital networks",
  "mission": "Help clinics spend less time on the phone booking appointments and more time with patients.",
  "culture_tone": "growing faster than its systems"
}
```

## team
```json
{
  "function": "customer support",
  "owns": "the chat, email and phone queue for clinic front-desk staff: help with booking rules, calendar errors, reminder texts and account setup; a target of first reply within 2 hours",
  "sits_in": "the Customer Experience group, reporting to the Director of Customer Experience, next to the Customer Success team that manages the largest clinic accounts",
  "reports": 6,
  "named_reports": [
    "Remi",
    "Jan",
    "Ravi"
  ],
  "unnamed_reports": [
    "two specialists who cover the evening chat shift",
    "one specialist who handles new account setup requests"
  ]
}
```

## player
```json
{
  "name": "Cleo",
  "how_they_got_the_job": "Promoted from senior support specialist on this same team after the previous manager moved to another company; three months ago Cleo sat at the next desk over from the people they now manage.",
  "pulls": [
    "Still the person everyone pings when a ticket gets hard, because Cleo was the best at the hardest tickets for four years.",
    "Ate lunch with the team every day as a peer and still gets invited to the group chat where people vent about management."
  ]
}
```

## cast
```json
{
  "reports": [
    {
      "name": "Remi",
      "role": "Senior support specialist; handles escalated tickets and calendar bugs that need to go to engineering",
      "strength": "Knows the product more deeply than anyone on the team and can diagnose a strange calendar error in minutes.",
      "growth_edge": "Fixes hard problems quietly themselves instead of writing down the fix or teaching it, so the rest of the team stays dependent on them and they become the bottleneck whenever they are out or overloaded."
    },
    {
      "name": "Jan",
      "role": "Support specialist; owns the team's saved replies, routing rules and weekly ticket reports",
      "strength": "Builds clever tools and spots patterns in ticket data that nobody else sees, like which clinic settings cause the most calls.",
      "growth_edge": "When stuck, goes quiet and keeps trying alone for days instead of asking for help, so deadlines slip without warning and the people waiting on their work find out late."
    },
    {
      "name": "Ravi",
      "role": "Support specialist; works the phone queue and most calls with upset clinic managers",
      "strength": "Calm and warm with frustrated callers; has the team's highest customer satisfaction score at 96 percent.",
      "growth_edge": "Avoids disagreeing in the moment and agrees to timelines they cannot meet, then misses them, and teammates quietly pick up the follow-ups they dropped."
    }
  ],
  "boss": {
    "name": "Noor",
    "role": "Director of Customer Experience; manages Cleo and the Customer Success manager",
    "strength": "Keeps the focus on what clinics actually experience and defends the support team in leadership meetings.",
    "visible_to_player": "Clear and decisive, answers chat messages within minutes, praises in public. In busy weeks hands down goals in a single line and expects Cleo to fill in the details without checking back.",
    "growth_edge_hidden": "Agrees to dates with senior leadership before checking with the teams who will do the work, then passes the pressure down as if the date were fixed."
  },
  "peer": {
    "name": "Teo",
    "role": "Manager of Customer Success; their team of account managers owns the relationships with the largest clinic groups and hospital networks",
    "strength": "Knows the big customers personally and is trusted by them; excellent at keeping relationships warm through a bad week.",
    "visible_to_player": "Friendly, generous with credit, often asks for favors in a quick hallway or chat message rather than a planned request.",
    "growth_edge_hidden": "Promises customers extra help or faster timelines before checking whether support has the capacity to deliver it."
  }
}
```

## pressures
```json
{
  "company_priorities": [
    {
      "priority": "Win and launch hospital networks as customers",
      "lands_on_team": "Set up and staff a dedicated support lane for Northfield Health, a new customer with 40 clinics, before its launch in month 4, and keep its first-reply time under 1 hour."
    },
    {
      "priority": "Move every customer-facing team onto one new help desk system",
      "lands_on_team": "Move the team's 300 saved replies, routing rules and weekly reports into the new help desk by month 8 without letting reply times slip."
    }
  ],
  "constraint": {
    "type": "headcount",
    "detail": "Headcount is frozen at 6 for the first year; no new hires or contractors, even as ticket volume grows about 25 percent."
  },
  "outside_event": {
    "event": "A new state rule takes effect requiring clinics to send appointment reminder texts with a plain-language way to opt out; clinics will call support asking how to change their reminder settings.",
    "month": 10
  },
  "year_two_scope_growth": {
    "month": 12,
    "detail": "Front-desk training calls for newly signed clinics move from Customer Success to Cleo's team permanently, about 15 one-hour calls a week."
  }
}
```

## watching
```json
{
  "boss": "That the Northfield launch goes smoothly, first-reply time stays under 2 hours, the help desk move lands on time, and they never hear about a problem from someone other than Cleo first.",
  "team": "Whether Cleo still treats them as people rather than a queue, whether the workload is split fairly, and whether anyone has a real path to grow on this team.",
  "peer": "That Northfield renews in month 24 and that their biggest customers never wait on support or hear 'we can't' from Cleo's team."
}
```

**Review note (Nov 30):** `pressures` says the team must staff "a dedicated support lane" for Northfield. That is the likely source of "lane" in AI text, despite shared rule 6. `watching.boss` also says "the help desk move lands on time". Shared rule 7 bans "land" in AI text. This is input, not output, so it may be fine, but it could prime the AI to use the word.

Extracted verbatim from `index.html` at tag `v1.0-class-submission`. `index.html` is the source of truth; this copy is documentation and is not read by the game.
