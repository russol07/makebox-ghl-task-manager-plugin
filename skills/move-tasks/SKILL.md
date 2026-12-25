---
name: move-tasks
description: Change the date, owner or text of GoHighLevel tasks, one or many, for example move everything overdue to Monday or hand over the tasks of a colleague, with old and new values shown first, after approval. Use when someone says move, postpone, reschedule, snooze, shift, reassign, hand over or rename tasks, not booked visits.
---

# Move and hand over tasks

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing tasks is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find exactly these tasks

Read them as in [reading tasks](../../references/reading-tasks.md). "Everything overdue" means open tasks with a due time in the past, of the person who asks, not of the whole team. If tasks of others are among them, show whose they are and ask.

One task named by words, and two fit: show both with customer and date, and ask.

## Choose the new date

- Keep the time of day, unless the person names one.
- "Monday" is the next Monday after today. Say the date.
- Many tasks for one day: count what is already there. "Monday would have 11 tasks." Offer to spread them, with a suggestion, but do what the person wants.
- A task that has a promise to a customer in its text: say that the customer expects something by the old date, and offer a short message to them as a separate step.
- More than 30 days overdue: ask whether moving still makes sense, or whether it is done or no longer needed.

A visit with a customer is an appointment, not a task. Moving the task does not move the visit. Say so if the title sounds like one.

## Hand over

The new owner needs a user ID; how to find it is in the reference. Show how many tasks go from whom to whom. The colleague is not told by Claude; whether GoHighLevel notifies them depends on its settings.

## Show, ask, do

A table: task, customer, old date, new date, and old and new owner if that changes. One question, then wait. "Move it to Monday" is the order to prepare this table, not the yes. After the yes for exactly this list, following [before any change](../../references/approval.md) and [changing tasks](../../references/changing-tasks.md), change them one by one, each with `title`, `body`, `dueDate` and `assignedTo` together: the approved new date or owner, and the others as you read them. Read every task back and count only what shows the new value; name the ones that still show the old one. Leave out by yourself, and say so, what already has the wanted date.

Report done, skipped and failed. Keep the old dates in the answer, so the change can be taken back.

Tasks on a project board: [project boards](../../references/project-boards.md). Field names: [tools](../../references/tools.md). Not signed in: give the list with new dates to change by hand.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
