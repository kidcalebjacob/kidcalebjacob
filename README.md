<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Caleb Jacob Chrapko — Founder, Kenoo" src="./assets/header-light.svg" width="100%">
</picture>

<br>

Most founders stitch together twelve tools and a spreadsheet. I got tired of that, so I'm building **[Kenoo](https://kenoo.io)**: one workspace for the work, the money, the calendar and the body. Every app talks to the others, and every app talks to AI.

<br>

### Today

> Pulled from the way my calendar actually plans a day. The scheduler picks the order, I just show up.

| | | |
|:--|:--|:--|
| `09:00` | ◐ &nbsp;Ship whatever broke overnight | <sub>Projects</sub> |
| `10:30` | ◐ &nbsp;Teach the scheduler one more thing about how people really work | <sub>Calendar</sub> |
| `12:00` | ● &nbsp;Lunch, logged by a photo | <sub>Health</sub> |
| `13:00` | ◌ &nbsp;Let the ad engine decide what to pause. It's usually right | <sub>AdPilot</sub> |
| `15:00` | ◌ &nbsp;Reconcile the month before it reconciles me | <sub>Finance</sub> |
| `17:00` | ◌ &nbsp;Strength, upper body. PRs are tracked by the database, not my memory | <sub>Health</sub> |
| `21:00` | ◌ &nbsp;Journal. Highlight the one line worth keeping | <sub>Health</sub> |

<br>

### The workspace

<table>
<tr>
<td width="33%" valign="top">

**Projects**<br>
<sub>Tasks, custom statuses, subtasks, polls, share links, Slack that doesn't spam you.</sub>

</td>
<td width="33%" valign="top">

**Calendar**<br>
<sub>Auto-schedules your tasks around your meetings, keeps work in one piece, and clocks what really happened.</sub>

</td>
<td width="33%" valign="top">

**AdPilot**<br>
<sub>Runs ad spend by confidence, not vibes. Pauses what's losing, revives what deserves another shot.</sub>

</td>
</tr>
<tr>
<td valign="top">

**Workflows**<br>
<sub>Email campaigns, triggers, send windows and click tracking that can tell a person from a bot.</sub>

</td>
<td valign="top">

**CRM**<br>
<sub>People, companies, deals, a product library, proposals, and time that bills to the minute.</sub>

</td>
<td valign="top">

**Finance**<br>
<sub>Bank sync, invoices, subscriptions, investments and who owes who, without a bookkeeper.</sub>

</td>
</tr>
<tr>
<td valign="top">

**Health**<br>
<sub>Meals, workouts, goals that book themselves into your week, and a journal you'll actually reread.</sub>

</td>
<td valign="top">

**Mail**<br>
<sub>Your inbox, inside the same place as everything it's about.</sub>

</td>
<td valign="top">

**MCP**<br>
<sub>Claude and ChatGPT can drive all of it. Plan my day, log my lunch, check my ads: one sentence.</sub>

</td>
</tr>
</table>

<br>

### Shipped lately

```diff
+ Task polls, with deadlines and who-can-vote
+ Custom task statuses, per project, with 42 icons to pick from
+ Private meeting prep notes on every Google Calendar event
+ Journal highlights: select a line, keep it forever
+ Calendar events you can create by asking Claude
- Cancelled tasks quietly leave your calendar now
```

<br>

### How it's built

One monorepo, a lot of apps. **Next.js** and **React** on the front, **Supabase** and Postgres underneath (with most of the rules living in the database itself), **Python** workers on **AWS**, **Turborepo** holding it together, and an **MCP** server so the whole thing speaks AI natively.

<br>

### Before Kenoo

There was **WALLS**: an entertainment group, a [digital agency](https://digital.walls.agency), and a stack of tools I built to run them. Kenoo is what happened when those tools got good enough to stand on their own.

<br>

<p align="center">
  <a href="https://kenoo.io">kenoo.io</a> &nbsp;·&nbsp; <a href="https://developers.kenoo.io">developers.kenoo.io</a>
  <br><br>
  <sub>Still loading. That's the point.</sub>
</p>
