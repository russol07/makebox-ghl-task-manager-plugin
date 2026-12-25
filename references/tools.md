# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_locations_post_tasksearchfilter_7f943567`**: list tasks of all contacts, open or done, by owner or text

- In `body`: `contactId` [string], `completed` boolean, `assignedTo` [string], `query`, `limit` number, `skip` number

**`ghl_contacts_get_getalltasks_90e6945a`**: read all tasks of one contact

- `contactId*`

**`ghl_contacts_get_gettask_8853e20f`**: read one task, before and after a change

- `contactId*`
- `taskId*`

**`ghl_contacts_post_searchcontacts_421bca85`**: find the contact a task belongs to; in `body` send `query`, `page` and `pageLimit`

- `body*` object

**`ghl_contacts_get_getcontact_4470314e`**: turn a contact ID into a name

- `contactId*`

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: check the visits of a contact when a task is about one

- `contactId*`

**`ghl_users_get_getuser_e827a925`**: turn a user ID into a team member's name

- `userId*`

**`ghl_locations_get_getsubaccountformerlylocation_6999e859`**: read the company ID, needed only to look up a colleague

- No fields.

**`ghl_users_get_searchusers_d32a172a`**: find a colleague who has no task yet

- `companyId*`
- `query`
- `limit`

**`ghl_projects_get_getallspaces_02c881ad`**: list the project spaces; also shows if Project Management is on

- No fields.

**`ghl_projects_get_getfolders_0f95b840`**: list the folders of a space

- `spaceId*`
- `limit` number
- `cursor`

**`ghl_projects_get_getlistsinspace_75417b3f`**: list the lists of a space that are not in a folder

- `spaceId*`
- `limit` number
- `cursor`

**`ghl_projects_get_getlistsinfolder_50e88e6a`**: list the lists of a folder

- `folderId*`
- `limit` number
- `cursor`

**`ghl_projects_get_getliststatuses_dba423b2`**: read the columns of a list and which of them mean done

- `listId*`

**`ghl_projects_get_getuserswithlistaccess_17f75631`**: see who can work in a list

- `listId*`
- `limit` number

**`ghl_projects_post_searchtasks_99fca544`**: read or search project tasks by list, status, owner or date

- In `body`: `limit*` number, `searchAfter`, `query`, `filters` [{field*, operator*:eq|not_eq|gt|gte|lt|lte|contains|not_contains|contains_set|range|nested|exists|not_exists, value:string | number | boolean | []} | {group*:AND|OR, filters*:[object]}], `listIds` [string], `sort` [{field*:dueDate|startDate|createdAt|updatedAt, direction:asc|desc}]

**`ghl_projects_get_getataskbyid_18f023e5`**: read one project task, before and after a change

- `taskId*`

**`ghl_projects_get_gettaskcomments_ddfc260e`**: read the comments of one project task

- `taskId*`
- `skip` number
- `limit` number

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_contacts_post_createtask_7a13d5a7`**: add one task to a contact

- `contactId*`
- In `body`: `title*`, `body`, `dueDate*`, `completed*` boolean, `assignedTo`

**`ghl_contacts_put_updatetask_5e30fa4d`**: change date, text or owner of one task

- `contactId*`
- `taskId*`
- In `body`: `title`, `body`, `dueDate`, `assignedTo`
- Also in `body`, if the read gives them, send them back unchanged: `completed`

**`ghl_contacts_put_updatetaskcompleted_5a2948d0`**: mark one task as done or open again

- `contactId*`
- `taskId*`
- In `body`: `completed*` boolean

**`ghl_projects_post_createtask_b67574c6`**: add one task to a project list

- `listId*`
- In `body`: `title*`, `dueDate*`, `body`, `startDate`, `status`, `priority` number | number | number | number, `assignees` [string], `contactId`

**`ghl_projects_patch_updateataskorsubtask_444e4962`**: change status, date, owner, priority or text of one project task

- `taskId*`
- In `body`: `title`, `dueDate`, `startDate`, `status`, `priority` number | number | number | number, `assignees` [string]
- Send only the field that changes, never `customFields`: the read does not show them.

**`ghl_projects_put_movetask_d579472a`**: move one project task to another list

- `taskId*`
- In `body`: `listId*`

**`ghl_projects_post_createcomment_485a3aae`**: add one comment to a project task

- `taskId*`
- In `body`: `body*`
