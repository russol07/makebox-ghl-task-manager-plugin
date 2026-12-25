# Project boards

Project Management in GoHighLevel has spaces, folders in them, lists, and tasks in the lists. These tasks are not the same as the tasks on contacts.

## Is it on?

Call `ghl_projects_get_getallspaces_02c881ad` first. An answer with `tasks_kanban_disabled` in the error means that Project Management is off in this location. Say it in one sentence: "Project boards are not switched on in this location." Where to switch them on is not known, so do not name a menu; the person can ask GoHighLevel support or their agency. Then offer to use tasks on contacts. Do not try the other project tools and do not repeat the call.

An empty `spaces` list means it is on but nothing is set up yet, or the connection has no access to a private space.

## Find the way

1. Space by name from `spaces`.
2. Lists: `ghl_projects_get_getlistsinspace_75417b3f`, and for each folder from `ghl_projects_get_getfolders_0f95b840` its `ghl_projects_get_getlistsinfolder_50e88e6a`. Both, or lists are missed.
3. Columns: `ghl_projects_get_getliststatuses_dba423b2`. Each status has a `key` for the calls and a `label` for the person. Statuses of the group `done` mean complete.
4. Tasks: `ghl_projects_post_searchtasks_99fca544` with `limit: 100`, `listIds` (10 at most) and `sort: [{"field": "dueDate", "direction": "asc"}]`. More: `searchAfter` from the answer. For everything of one person or a period use `filters`, such as `{"field": "assignees", "operator": "eq", "value": "user ID"}` or `{"field": "dueDate", "operator": "lte", "value": "2027-01-15T23:59:59-05:00"}`. The day ends in the time zone of the location, so use its offset on that day; if only UTC is accepted, the same moment is `2027-01-16T04:59:59Z`.

Title, status and dates are in `properties`. `statusGroup: "done"` is finished. Priority 1 is the highest, 4 the lowest.

## Change

- **New task:** `ghl_projects_post_createtask_b67574c6` with `listId` and in `body` `title` and `dueDate`; both are required. `status` is a key of this list.
- **Next column, done, date, owner:** `ghl_projects_patch_updateataskorsubtask_444e4962`. Send only the field that changes and never `customFields`; afterwards compare title, text, date, owner and column with before. For done set `status` to a key from the done group. Never send `statusGroup`. One owner only: `assignees: ["user ID"]`, somebody from `ghl_projects_get_getuserswithlistaccess_17f75631`.
- **Another list:** `ghl_projects_put_movetask_d579472a`. The columns there can be different; read them first. An answer with 409 means the task is already on that list or not where you thought: read it again and report, do not repeat.
- **Comment:** `ghl_projects_post_createcomment_485a3aae` with simple text such as `<p>Samples ordered.</p>`.

Read back with `ghl_projects_get_getataskbyid_18f023e5`.
