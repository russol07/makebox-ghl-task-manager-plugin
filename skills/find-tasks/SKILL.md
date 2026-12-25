---
name: find-tasks
description: Search GoHighLevel tasks - open, overdue or done, by owner, customer, date or words - and show who has how much to do. Use when someone asks which tasks are open or late, what a colleague is working on, what was finished, what is planned for a customer, or for tasks without an owner.
---

# Find tasks

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so searching your tasks is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Search

Turn the question into filters as in [reading tasks](../../references/reading-tasks.md):

- **Overdue:** open tasks, then compare the date yourself.
- **By colleague:** needs the user ID behind the name.
- **By customer:** find the contact, then read their tasks. Two contacts fit: ask.
- **Done:** `completed: true`. The list does not say when something was finished, unless a row has such a date. Then say "done, due on 12 January", not "finished on 12 January".
- **Without an owner:** open tasks where the owner is empty.

"Tasks" of a location that works with project boards may be there and not on contacts. If the search on contacts finds nothing and the person expected something, look at [project boards](../../references/project-boards.md) once.

## Show

First the number and how you understood the question: "Dana has 6 open tasks, 2 of them overdue." Then a table: due, task, customer, owner. Overdue ones first, with the days: "4 days late". Up to 20 rows, then the number of the rest.

**Who has how much:** one line per person with open, overdue and next due date. These are counts, not a judgement: tasks differ in size, and only tasks that were entered are counted. Do not rank people.

Point out what makes the list unreliable, if you saw it: the same task twice for one customer, tasks without a date, tasks of somebody who has left the team.

Then offer one next step: move the overdue ones, give the ones without an owner to somebody, or mark some as done.

A permission is missing for one part: show the rest and name what is missing. Never write "no tasks" when the search failed.

Field names: [tools](../../references/tools.md). Not signed in: search and sort a pasted or uploaded list in the same way.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
