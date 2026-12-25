---
name: complete-tasks
description: Mark GoHighLevel tasks as done or open them again, one or several, after showing exactly which ones, after approval. Use when someone says done, finished, called or sent it, tick off, close or complete a task, I did all of today's tasks, or reopen a task that was closed by mistake.
---

# Complete tasks

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so marking tasks as done is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Match words to tasks

"Called Maya, sent Jon the quote" are two hints. Read the open tasks as in [reading tasks](../../references/reading-tasks.md) and find the task behind each one.

- One clear match: take it.
- Two tasks fit, for example two calls for the same customer: show both with dates and ask.
- No match: say so. Offer to add a note of what was done or a new task; do not tick a similar one.
- "All of today": show the full list first. Tasks with a time later today are marked; they may not be done yet.

A question such as "did I call Maya?" is not an order to mark something.

Old tasks to be cleaned up: "done" and "no longer needed" are different things, but GoHighLevel only knows done and open. If a task was not done, offer to add a line to its note such as "Not needed any more, 14 January" before it is closed. The old note stays: show the whole note as it will be, old text and new line, before the yes.

## Show, ask, do

Title, customer and due date of each task, and "open" becomes "done". Say once that a completed task can start a workflow. If the person has named one single task clearly and asked to close it, still show it and ask once; it is one short line.

After the yes, following [before any change](../../references/approval.md) and [changing tasks](../../references/changing-tasks.md), mark them one by one. A line for the note goes first, with `ghl_contacts_put_updatetask_5e30fa4d`: always send `title`, `body`, `dueDate` and `assignedTo` together as you read them, only the note changed, or the others may be lost.

Read every task back before you answer. Count as done only what now reads as done. A task that still reads as open: say that the change was accepted but the task still shows as open, and ask the person to look in GoHighLevel. The answer of the save is not this check.

Then the short result: "2 done. 3 are left for today, next: 2 pm, call Omar Hale." Suggest a next task for the customer only if the text shows one, such as "waits for the price".

## Open again

Read the task among the done ones, show it, ask, and set it back to open. Its old date is probably in the past, so ask for a new one in the same question.

On a project board "done" is a column: [project boards](../../references/project-boards.md). Instead of deleting a task offer to mark it done. If they still want it deleted, go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Field names: [tools](../../references/tools.md). Not signed in: give back the pasted list with the done ones ticked.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
