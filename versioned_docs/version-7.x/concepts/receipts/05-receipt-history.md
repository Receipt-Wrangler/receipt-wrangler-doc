# Receipt History

Every receipt keeps a history of its changes. The **Receipt History** drawer lists them newest first: who made each
change, when, and what each field was before and after. Use it to find out why a total changed, who resolved a
receipt, or when an image was removed.

![the Receipt History drawer for a Ridgeline Hardware receipt, with its summary and the newest changes first](/img/receipts/history/history-drawer.png)

## Opening the History

Open a saved receipt, in view or edit mode, and click **Receipt history** (the clock icon). It's the last button in
the receipt's header.

![the receipt header with the Receipt history button highlighted](/img/receipts/history/history-button.png)

The drawer opens on the right of the page. To close it, click **Close** (the **X**), press **Esc**, or click
**Receipt history** again.

* The button isn't on the form while you're adding a receipt, because there's nothing to show yet.
* In edit mode, the save bar at the bottom of the page shrinks to fit beside the drawer, so you can keep editing and
  save with the drawer open. Saving takes you back to view mode and closes the drawer.
* The drawer loads the history each time you open it. To see a change someone made while it was open, close it and
  open it again.

![the receipt in edit mode with the drawer open and the save bar beside it](/img/receipts/history/history-edit-mode.png)

Under the drawer's title is a summary, for example "14 changes · 6 saves · 3 contributors":

| Count | What it counts |
| --- | --- |
| changes | The field changes in every save, not counting the ones that created the receipt. |
| saves | The entries that succeeded, including the one that created the receipt. |
| contributors | The different people who made changes. **Quick Scan**, **Email Upload** and **System** each count once. |

## Who Can See the History

You need two group permissions in the receipt's group:

* **Read Receipts** (`group.receipts.read`), to see the receipt at all;
* **Read Receipt History** (`group.receipts.history.read`).

Without **Read Receipt History**, the **Receipt history** button isn't shown. See the
[Permissions Reference](../roles/04-permissions-reference.md).

Of the built-in group roles, only **Legacy Owner** includes it, so whoever creates a group can see the history of its
receipts. **Legacy Editor** and **Legacy Viewer** don't include it. To let other members see the history, give them a
group role that does; see [Managing Roles](../roles/02-managing-roles.md).

The permission is checked in the group the receipt is in now. If a receipt is moved to another group, that group's
roles decide who can see its history, including the entries from before the move. No application role grants it in
every group: an administrator needs **Read Receipt History** in the group too.

## Reading an Entry

Entries are grouped by day, under headings such as **Monday, Dec 21**. The year is added for days in an earlier year.
Days and times are in the app's time zone, which an administrator sets in **System Settings**.

Each entry shows:

* **who** made the change, with their avatar;
* **what** they did, for example "edited this receipt";
* **when**, as a time of day. Hover over it to see the full date and time;
* the **changes**, one row per field. The old value is struck through and the new value follows it, for example
  **Amount** $132.40 → $148.92. A value that was added shows only the new value, and one that was removed shows only
  the old one. An entry with more than four changes shows the first four and a **Show N more** button.

![an entry by Alex Morgan with five changes, the fifth behind Show 1 more](/img/receipts/history/history-entry.png)

### Who made the change

| Shown as | Meaning |
| --- | --- |
| A person's name | The person who made the change. If Receipt Wrangler can't find the account, it shows **Unknown user**. |
| **Quick Scan** | The receipt was created by [Quick Scan](../ai.md#quick-scan). |
| **Email Upload** | The receipt was created from an email sent to the group. See [Email Integration](../ai.md#email-integration). |
| **System** | Receipt Wrangler made the change on its own, with no person or upload behind it. |

### What they did

| Wording | When it's used |
| --- | --- |
| created this receipt | The receipt was added, by hand, by Quick Scan, from an email, or as a [duplicate](./02-managing-receipts.md#duplicating-receipts). Its rows list the values the receipt started with. |
| edited this receipt | A save changed the receipt's details, items or shares. A save that changed nothing reads the same way, with no rows. |
| changed the status | Only the status changed, along with what changes with it: the resolved date, the shares' statuses, and a comment left at the same time. |
| resolved this receipt | The same as **changed the status**, when the new status is **Resolved**. |
| updated images and comments | Only comments or images were added or removed. |
| tried to save changes | The save failed. See [Failed saves](#failed-saves). |

### What changed

| Row | What it shows |
| --- | --- |
| **Name**, **Amount**, **Receipt Date**, **Group**, **Paid By**, **Status**, **Resolved Date** | The receipt's own fields. |
| **Categories**, **Tags** | A category or tag that was added or removed. |
| A custom field's name, for example **Payment method** | The [custom field](../custom-fields/01-overview.md)'s value. |
| **Item:** *item name* | An item that was added or removed, or whose amount changed. |
| **Share:** *person* | A share that was added or removed, or whose amount or status changed. |
| **Item categories:** *item name*, **Item tags:** *item name* | A category or tag added to or removed from an item or share. |
| **Comment** | A comment that was added or deleted, with its author and text, for example **Sam Rivera: “Kept the receipt for the paint in case we need to return …”**. Long comments are shortened like this one; hover over one to read it all. |
| **Image** | An image that was uploaded or removed, by file name. |
| **Inbox**, **Sender** | On a receipt that came in by email, the creation entry lists the inbox the email was sent to and who sent it. |

Record-keeping values, such as when the receipt was last updated, are never listed. Items and shares are matched by
their name and the person they're charged to, so renaming an item shows as one item removed and another added. Only a
share's status is listed: when a receipt's status changes its items' statuses too, the history doesn't repeat that for
every item.

## Which Changes Are Recorded

An entry is added each time someone:

* adds the receipt, including with Quick Scan, by email or by duplicating another receipt;
* saves the receipt form;
* adds or deletes a comment;
* uploads or removes an image;
* changes the receipt's status with [Bulk Status Update](./03-receipts-table.md#bulk-status-update). The comment left
  with it is part of the same entry.

### Failed saves

If a save fails, its entry reads "tried to save changes" and shows **Save failed**, followed by the error. Nothing was
changed, so the entry has no rows and no **View JSON**, and it isn't counted in the summary's changes or saves.

### Older entries

Comments, images and Bulk Status Update weren't recorded before receipt history was added, so those changes from
before then have no entries of their own. Some older versions of Receipt Wrangler also recorded edits with less detail
about the receipt before the change. Edits from those versions still appear, with a note:

* "Recorded by an older version — compared against the previous update", followed by a date. The entry is compared
  with the nearest earlier full copy of the receipt instead, so a change made in between that wasn't recorded at the
  time, such as a Bulk Status Update, shows up in this entry too.
* "Recorded by an older version with no earlier complete copy. Some changes may be inaccurate." There's no earlier
  copy to compare against, so treat the "before" values with care.

## View JSON

Every entry that changed the receipt has a **View JSON** link under its heading. It shows the receipt as it was
stored: for the creation, the receipt as it was created; for any other entry, a `before` and an `after` copy. Click
**Hide JSON** to fold it away.

![an entry with View JSON open, showing the before and after copies](/img/receipts/history/history-view-json.png)

The JSON is hidden from you in the same way as the rest of the history (see below).

## What You Don't See

The history only shows what you're allowed to see on the receipt today, in the group it's in now. That applies to
every entry, however old:

* In a group with [Isolate members](../groups/04-managing-groups.md#isolate-members) turned on, entries made by a
  member who is hidden from you are left out. In the JSON, a hidden member's comments are left out and their name is
  removed wherever it appears, as on the receipt itself.
* If your group role's [Paid-by visibility](../roles/02-managing-roles.md#paid-by-visibility) hides who paid for the
  receipt before or after a change, that entry is left out.
* Categories and tags your group role's [Category & tag access](../roles/02-managing-roles.md#category--tag-access)
  doesn't grant are left out of the rows and the JSON.
* When a receipt was moved from a group you don't belong to, the **Group** row shows **(Restricted)** instead of that
  group's name, unless your application role has **Read All Groups** (`app.groups.read`).

Hidden entries also don't count toward the summary.

Administrators with **Read System Tasks** (`app.system-tasks.read`) can see the same saves, unfiltered, on the
[System Tasks](../system-tasks.md#task-types) page. Each later save is an **Updated Receipt** task. The save that
created the receipt is a **Receipt Uploaded** task: a row of its own for a receipt added through the form or
duplicated, or a step inside the **Quick Scan** or **Email Upload** task that created it.

## In the Mobile App

In the mobile app, open a receipt, tap the **⋮** menu and choose **History**. The menu has it in both view and edit
mode, once the receipt has loaded. It needs the same permissions as on the web.

The **Receipt History** screen lists the same entries under day headings, with the summary at the top. Pull down to
reload it. It differs from the web in a few ways:

* An entry shows its first three changes before **Show N more**.
* There's no **View JSON**.
* Days and times are shown in your phone's time zone, not the app's. An entry from late in the evening can fall under
  a different day than it does on the web.
