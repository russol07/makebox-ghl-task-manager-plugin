---
name: project-boards
description: Work with GoHighLevel Project Management - see spaces, lists and columns, add project tasks, move them to another column or list, assign, comment, after approval. Use when someone mentions a project, project board, kanban, space, project list or sprint, asks how a project is going, or wants a task that belongs to no customer.
---

# Project boards

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so working with project boards is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Check that they are on

Follow [project boards](../../references/project-boards.md), starting with the list of spaces. If Project Management is off in this location, say it in one sentence and offer to do the same with tasks on contacts. Do not show an error code and do not try again.

## Show a project

Find the space or list by name; two fit: ask. Then:

- one line: how many tasks, how many done, how many late;
- the columns in their own order, each with its number and up to five tasks with owner and date;
- what stands still: late tasks, tasks without an owner, and tasks that were not touched for two weeks (`updatedAt`).

"How is the project going?" gets an answer from this data: done of all, what is late, what comes next. No forecast of a finish date unless the person asks, and then with the reason. Read the comments (`ghl_projects_get_gettaskcomments_ddfc260e`) only when somebody asks about this one task.

## Change

- **Add:** list, title and due date are required. No date given: suggest one and mark it. Take the first column unless the person names another.
- **Move on:** use the names of the columns as they are. "Done" is the column of the done group; if there are two, ask.
- **Assign:** one person per task, somebody with access to this list.
- **Move to another list:** say that the columns there may differ, and which one it will get.
- **Comment:** the team sees it. Show the text.

Show old and new values, ask once for the list and wait, also when the order names everything. After the yes follow [before any change](../../references/approval.md). A new or completed task can start a workflow. Read back and report.

## Not part of this

Creating, changing or deleting spaces, folders and lists, access rights, and deleting tasks: there are no ready steps here, go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md). Access of team members is changed in GoHighLevel only. Offer to write the structure of a new project as a text: lists, columns, first tasks.

A to-do about a customer is often better as a task on the contact, where it shows next to the messages. Say so when it fits; the person decides.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: make a board as a table from what the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
