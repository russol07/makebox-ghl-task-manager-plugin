# Changing tasks

Each change needs `contactId` and `taskId`, both from the task you have just read.

| Change | Tool | `body` |
|---|---|---|
| New task | `ghl_contacts_post_createtask_7a13d5a7` (only `contactId`) | `title`, `dueDate`, `completed: false`, and if wanted `body`, `assignedTo` |
| Date, text, owner | `ghl_contacts_put_updatetask_5e30fa4d` | `title`, `body`, `dueDate`, `assignedTo` as you read them, with the new value in place |
| Done, or open again | `ghl_contacts_put_updatetaskcompleted_5a2948d0` | `completed: true` or `false` |

- **Nothing gets lost.** What GoHighLevel does with a field you leave out is not documented, so read the task right before the change and send all four; leave out only an owner that is empty. The note is replaced as a whole: to add a line, send the old text with the new line under it. After the first change check that title, note, date and owner are as they should be.
- **`dueDate`** is ISO time in UTC. 10 am in New York in winter is `T15:00:00Z`, in summer `T14:00:00Z`. Check the day after the conversion.
- **Moving to another day** keeps the time of day unless the person says a time.
- **No time given** for a new task: 9 am, or for today the next full hour. Say which one you took.
- **Never in the past** without asking.
- **Weekend:** if the new day is a Saturday or Sunday, mention it once.
- **Owner:** a user ID, never a name. Not given: leave the field out and say "no owner".
- **Workflows:** a new or completed task can start a workflow in GoHighLevel. Say so once before the yes.
- **Repeating tasks:** a done task may bring up the next one by itself. If a new open task with the same title appears, that is why.

One yes can cover a list if the list shows every task with its customer, the old and the new value. For the order, long lists and errors follow [before any change](approval.md).

At the end read the changed tasks back (one with `ghl_contacts_get_gettask_8853e20f`, many with the list) and report done, skipped and failed, by title. Offer to put back the old dates if the person wants.
