---
name: plan-my-day
description: Make a plan for the day or week from GoHighLevel tasks - overdue, today and later, in a sensible order with the customer behind each one. Use when someone asks what to do today, what is on my list, for a daily or morning plan, where to start, what is most urgent, or what is due this week, also with a pasted to-do list.
---

# Plan my day

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your tasks is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

All open tasks as in [reading tasks](../../references/reading-tasks.md), for the person who asks. Sort them into overdue, today and later. If project boards are used and the person means them too, add tasks from there with their list name. If boards are switched off, do not mention them.

A task about a visit ("prepare for Jon's measuring") is only right if the visit still stands. Check `ghl_contacts_get_getappointmentsforcontact_57add2cd` for such a task due today, not for all.

## Order

1. Tasks with a fixed time today, at their time.
2. Promises to customers that are overdue, oldest promise first.
3. Other tasks for today.
4. Overdue tasks that nobody waits for.

You know this only from title, note and date. Say why something is on top in a few words, and do not invent urgency.

## Show

Start with one line: "9 open tasks: 3 overdue, 4 for today." Then the plan, up to seven lines: time or "any time", what, for whom. The rest as a number, with the offer to show it.

More for today than a day can hold: say so and suggest which ones could move, with a day for each. A task more than 30 days overdue: ask whether it is still needed. Done, moved or kept is the person's choice.

Use [the window](../../references/window.md) if this app can: three columns where the person ticks what is done and picks new days. What comes back in the chat is a wish, not yet a change.

Nothing due today: say that, and name the next task and its date.

## After it

Offer one step: move the ones that do not fit, mark something as done, or draft what is needed for the first task. Any change goes through [before any change](../../references/approval.md) and [changing tasks](../../references/changing-tasks.md), with old and new date shown.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: make the plan from the pasted list in the same order.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
