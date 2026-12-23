# Receipts Table

The receipts table is where you find, review and act on a group's receipts. From here you can filter and sort the
list, pick which columns to show, select receipts to work through or update in bulk, see who owes whom, and export
what you're looking at.

![the Household receipts table with the toolbar above the list of receipts](/img/receipts/table/receipts-table-overview.png)

## Opening the Receipts Table

Click the **Receipt List** button (the receipt icon) in the header. It opens the table for the group you currently
have selected.

To look at another group's receipts, open the sidebar with the **Toggle sidebar** button and click the group. That
takes you to the group's dashboard; click **Receipt List** from there to open its table.

The page is titled with the group's name followed by "Receipts", for example **Household Receipts**. If the group's
name already contains the word "receipt", the name is used on its own. Seeing the table requires the
**Read Receipts** permission (`group.receipts.read`) in the group. See the
[Permissions Reference](../roles/04-permissions-reference.md) for every permission mentioned on this page.

### The All group

The **All** group shows receipts from every group you belong to, under the title **All Receipts**. It works the same
way as a single group's table, with two differences:

* The filter dialog has an extra **Group** field, so you can narrow the list to one or more of your groups.
* The [Receipt Summary](#receipt-summary) borrows its layout from one of your groups, because the All group has no
  settings of its own.

## The Toolbar

The toolbar sits to the right of the page title.

![the toolbar with Add Receipt, the month stepper, the date field picker, the filter button and More actions](/img/receipts/table/toolbar.png)

From left to right:

| Control | What it does | When it's shown |
| --- | --- | --- |
| **Add Receipt** | Opens a blank receipt form. See [Adding Receipts](./02-managing-receipts.md#adding-receipts). | You hold **Create Receipts** (`group.receipts.create`). |
| Month stepper | Filters the table to one month. See [Filtering by Month](#filtering-by-month). | Always. |
| Date field picker | Chooses which date the month stepper filters on. Its tooltip is **Choose which date field to filter on**. | Always. |
| **Filter Receipts** (funnel icon) | Opens the filter dialog. A badge shows how many filters are applied. See [Filtering Receipts](#filtering-receipts). | Always. |
| **Reset filter** | Clears every filter at once. | At least one filter is applied. |
| **Start Queue** | Opens the selected receipts one after another. See [Selecting Receipts](#selecting-receipts). | More than one receipt is selected. |
| **More actions** (three dots) | Opens the menu below. | Always. |

### More actions

![the More actions menu with Quick Scan, Export all receipts and Configure Columns](/img/receipts/table/more-actions-menu.png)

| Menu item | What it does | When it's shown |
| --- | --- | --- |
| **Quick Scan** | Opens the Quick Scan dialog, which creates receipts from images using AI. See [AI](../ai.md). | You hold **Quick Scan Receipts** (`group.receipts.quick-scan`) and AI receipt processing is set up. |
| **Export all receipts** | Downloads the receipts that match your filters. See [Exporting Receipts](#exporting-receipts). | The table is showing at least one receipt. |
| **Configure Columns** | Chooses and orders the table's columns. See [Configuring Columns](#configuring-columns). | Always. |
| **Poll email(s)** | Asks Receipt Wrangler to check the group's email inbox for new receipts now, instead of waiting for the next scheduled check. | You hold **Poll Inbound Email** (`group.email.poll`), the group has [email integration](../groups/04-managing-groups.md#enable-email-integration) turned on, and AI receipt processing is set up. |
| **Bulk Status Update** | Changes the status of the selected receipts. See [Bulk Status Update](#bulk-status-update). | At least one receipt is selected and you hold **Update Receipts** (`group.receipts.update`). |
| **Delete Selected Receipts** | Deletes the selected receipts. See [Delete Selected Receipts](#delete-selected-receipts). | At least one receipt is selected and you hold **Delete Receipts** (`group.receipts.delete`) in the group of at least one of them. |

While receipts are selected, the menu also shows how many, for example **3 selected**, above the selection actions.

## Columns and Sorting

These columns are shown by default, in this order:

| Column | Shows |
| --- | --- |
| **Added At** | The date the receipt was added to Receipt Wrangler. |
| **Receipt Date** | The date on the receipt. |
| **Name** | The receipt's name. Click it to open the receipt. |
| **Paid By** | Who paid. |
| **Amount** | The receipt total. |
| **Categories** | The receipt's categories. |
| **Tags** | The receipt's tags. |
| **Status** | The status, as a colored chip. |
| **Resolved Date** | The date and time the receipt was resolved, if it has been. |

Two more kinds of column are available but hidden until you turn them on in [Configure Columns](#configuring-columns):

* **Comment** shows the receipt's first comment. Hover over it to read long comments in full.
* **Custom field columns**, one for each [custom field](../custom-fields/01-overview.md), named after the field.
  Values are shown in the field's format, for example `$18.00` for a currency field. These columns need the
  **Read Custom Fields** permission (`app.custom-fields.read`).

![the table with the Comment column and a Tip custom field column turned on](/img/receipts/table/comment-and-custom-columns.png)

### The Actions column

The last column, **Actions**, has up to three buttons on each row:

* **Edit** (pencil): opens the receipt's edit form. Needs **Update Receipts** (`group.receipts.update`).
* **Preview** (eye): opens the receipt in a panel beside the table. Everyone who can see the table has it. See
  [Previewing a Receipt](#previewing-a-receipt).
* **More actions** (three dots): opens a menu with the actions below. It's only shown when you can use at least one of
  them.
  * **Duplicate**: asks you to confirm, then makes a copy of the receipt. Needs **Duplicate Receipts**
    (`group.receipts.duplicate`). See [Duplicating Receipts](./02-managing-receipts.md#duplicating-receipts).
  * **Delete**: asks "Are you sure you would like to delete the receipt ...? This action is irreversible.", then
    deletes it. Needs **Delete Receipts** (`group.receipts.delete`).

![three rows of the table with the Edit, Preview and More actions buttons, Preview highlighted](/img/receipts/table/row-actions.png)

![a row's More actions menu with Duplicate and Delete](/img/receipts/table/row-actions-menu.png)

Each button checks your permissions in the receipt's own group, so on the [All group](#the-all-group) a row can show
different buttons from the row above it.

When the table is too wide for the page, for example while the preview panel is open, it scrolls sideways and the
**Actions** column stays pinned to the right.

### Sorting

Click a column header to sort by it, and click again to reverse the order. Every column can be sorted except
**Categories**, **Tags** and **Actions**. By default the table is sorted by **Added At**, newest first. Sorting by a
custom field keeps the receipts that have no value for it.

### Paging

The bottom of the table shows how many receipts match, for example "1 – 50 of 60". Use **Items per page** to show 5,
15, 25, 50 (the default) or 100 receipts, and the arrows to move between pages or jump to the first or last page.

## Previewing a Receipt

The preview panel shows a receipt's details beside the table, so you can check receipts one after another without
leaving the list.

Click **Preview** (the eye icon) in a receipt's row. The panel opens on the right and the row is highlighted. When
there's room, the table moves over to make space for the panel. In a narrow window, the panel covers part of the table
instead.

![the receipts table with the preview panel open on the right, showing a Summit Warehouse Club receipt](/img/receipts/table/preview-panel.png)

From top to bottom, the panel shows:

| Part | What it shows |
| --- | --- |
| Header | **Receipt preview** and the receipt's place on the page, for example **· 3 of 11**, then **Previous receipt** and **Next receipt** (the up and down arrows) and **Close**. |
| Title | The status, the receipt date, the name, the amount and who paid. |
| Jump links | One for each of the sections below that has something in it, for example **2 people**, **3 items** and **2 comments**. Click one to scroll to that section. |
| **Images** | The first three images. Click one to open it full screen. If there are more, **+N more** opens the receipt. With none, it reads "No images attached." |
| Details | **Categories** and **Tags** ("None" if there aren't any), **Added At** with who added the receipt, **Resolved Date** when it has one, and every custom field on the receipt. An empty custom field shows "—". |
| **Shares** | Who owes what. See [Shares in the panel](#shares-in-the-panel). |
| **Items** | The first five items, each with how it's charged: "Split 2 ways", "Charged to Sam Rivera" or "Not charged to anyone". **Show all N items** lists the rest. The section is left out when the receipt has no items. |
| **Comments** | The latest three comments, oldest first, with who wrote them and when. **Show N earlier comments** shows the rest. With none, it reads "No comments yet." |
| Footer | **Open Receipt**, which opens the receipt's page, and **Edit**, which opens its edit form. **Edit** is only shown if you hold **Update Receipts** (`group.receipts.update`) in the receipt's group. |

If the receipt's group hides images, comments, categories or tags in its
[Group Receipt Settings](../groups/05-group-receipt-settings.md#settings), the panel leaves those out too.

### Shares in the panel

![the Shares section of the panel, with Sam Rivera expanded to show a part of the groceries and the coffee beans](/img/receipts/table/preview-panel-shares.png)

Each person with a share gets a row with their total, how many shares they have, what part of the receipt's amount
they make up (for example "2 shares · 49.64% of total"), and the status of their shares: **Open**, **Resolved** or
**Draft**, or "1 of 2 resolved" when the shares differ. Click a person to see the shares behind their total. A share
split from an item shows its part of it, for example "1/2 of $160.00". A receipt without shares reads "Not split."

The line next to the **Shares** heading sums up what's owed:

* "$106.42 still owed to Alex Morgan" adds up the **Open** shares of everyone except the person who paid;
* "All resolved" when every share is **Resolved**;
* "Nothing owed to Alex Morgan" when nothing is owed, but not every share is resolved, for example because the only
  open share belongs to the person who paid, or a share is still a **Draft**.

See [How shares work](./02-managing-receipts.md#how-shares-work).

### Moving between receipts

* **Previous receipt** and **Next receipt** step through the receipts on the current page, in the table's order. They
  stop at the first and last receipt on the page; the panel doesn't move on to another page.
* Clicking **Preview** on another row switches the panel to that receipt.
* Images load a moment after you stop on a receipt, so stepping quickly through the list doesn't wait for them.

### Opening an image

Click an image in the panel to open it in the full-screen viewer, titled with the receipt's name. Press **Esc** or
click **Close** (the **X**) to go back to the panel.

![the full-screen image viewer opened from the preview panel](/img/receipts/table/preview-image-fullscreen.png)

### Closing the panel

Click **Close** (the **X**), press **Esc**, or click the row's **Preview** button again. The panel also closes by itself
when its receipt leaves the page, for example when you delete it, change the filters so it no longer matches, or go to
another page.

If a [Bulk Status Update](#bulk-status-update) changes the receipt you're previewing, the panel updates to show its new
status.

## Filtering Receipts

Click **Filter Receipts** (the funnel icon) to open the **Filter Receipts** dialog.

![the Filter Receipts dialog with an Amount greater than $100 filter and a Status filter](/img/receipts/table/filter-dialog.png)

Each row is one field. Enter a value on the left and choose an **Operation** on the right. Only rows with a value
are applied, and a receipt has to match all of them. Click the check mark (**Apply filter**) to apply your changes,
or the **X** (**Cancel**) to close the dialog without changing anything. Applying takes you back to the first page.

| Field | Operations |
| --- | --- |
| **Receipt Date** | Equals, Greater than, Less than, Between, Within current month |
| **Name** | Contains, Equals |
| **Paid by** | Contains (paid by any of the people you pick) |
| **Group** (All group only) | Contains (in any of the groups you pick) |
| **Amount** | Equals, Greater than, Less than, Between |
| **Categories** | Contains (has any of the categories you pick) |
| **Tags** | Contains (has any of the tags you pick) |
| **Status** | Contains (has any of the statuses you pick: Open, Needs Attention, Resolved, Draft, Declined) |
| **Resolved Date** | Equals, Greater than, Less than, Between, Within current month |
| **Added At** | Equals, Greater than, Less than, Between, Within current month |

When you enter a value, the **Operation** fills in by itself: **Contains** for Name and the list fields, **Equals**
for Amount. Change it if you want a different comparison. For the date fields, pick the operation you want after
choosing a date. If you clear a value, its operation clears too. A row with a value can't be applied without an
operation.

The **Categories** and **Tags** lists only offer the categories and tags you're allowed to see in the group.

### Between

Choosing **Between** splits the value into two fields, for example **Start Amount** and **End Amount**. Fill in both.
If the start is later than the end, the dialog shows "Start Receipt Date is invalid." (or the same message for the
field you're using) and won't apply the filter until you fix it.

### Within current month

**Within current month** needs no value. The dialog shows the range it covers, from the first of the current month to
the end of today, and the range moves with the calendar: next month, the same filter shows next month's receipts.

### Custom fields

You can also filter on the values of [custom fields](../custom-fields/01-overview.md). If your application role has
**Read Custom Fields** (`app.custom-fields.read`), the dialog has two sections: the fields above, under
**Receipt Fields**, and a **Custom Fields** section below them.

1. Click **Add Custom Field** (the **+** next to the **Custom Fields** heading).

   ![the Custom Fields section of the Filter Receipts dialog with the Add Custom Field button highlighted](/img/receipts/table/custom-field-filter-add-button.png)

2. In the **Add Custom Field Filters** panel, check each field you want to filter on. Type in
   **Filter custom fields** to search by name, or click a type (**Text**, **Date**, **Select**, **Currency** or
   **Yes/No**) to list only fields of that type. **Clear all** unchecks every field.

   ![the Add Custom Field Filters panel with Payment method, Reimbursable and Tip checked](/img/receipts/table/custom-field-picker.png)

3. Click outside the panel or press **Esc** to close it. Each checked field is now a row, labelled with its name and
   type, for example **Payment method · Select**.
4. Fill in each row the same way as the rows above: a value, and an **Operation**.
5. Click the check mark (**Apply filter**).

![the Custom Fields section with Payment method, Reimbursable and Tip rows filled in](/img/receipts/table/custom-field-filter-rows.png)

| Type | Value | Operations |
| --- | --- | --- |
| Text | Text you type, up to 255 characters | Contains, Equals |
| Select | One or more of the field's options | Contains (has any of the options you pick) |
| Currency | An amount | Equals, Greater than, Less than, Between |
| Date | A date | Equals, Greater than, Less than, Between, Within current month |
| Yes/No | **Yes** or **No** | Equals |

The rows work like the ones above them: a receipt has to match every row in both sections, a row without a value is
ignored, and **Between** and **Within current month** behave as described above. A few things are specific to custom
fields:

* A receipt that has no value for a field never matches a row for that field, whatever the operation. Filtering
  **Reimbursable** for **No** finds receipts where the field is set to No, not receipts that don't have the field.
* To remove a row, click the **X** at its end, or uncheck the field in the panel.
* The section's subtitle shows how many custom fields you can add while it has no rows, and the badge next to the **+**
  shows how many rows it has.
* The footer of the dialog counts the filters you've filled in, in both sections, for example **3 filters applied**.
* If there are no custom fields yet, the panel says **No custom fields yet**. If your application role has
  **Create Custom Fields** (`app.custom-fields.create`), click **Create Custom Field** to make one without leaving the
  dialog. It's added as a row as soon as you save it.
* **Manage Custom Fields**, at the bottom of the panel, closes the dialog and opens the
  [Custom Fields](../custom-fields/02-custom-field-table.md) page.
* If a custom field is deleted, a filter on it matches nothing. The table removes such a filter the next time you open
  it, so it can't leave the table empty without you knowing why.

Custom field filters are only in this dialog. The filters of dashboard widgets don't have a **Custom Fields** section.

Without **Read Custom Fields**, there's no **Custom Fields** section. Because the table's filters belong to the browser
(see [What the Table Remembers](#what-the-table-remembers)), you might sign in where someone else set custom field
filters. The table then leaves them out for you: they don't filter your receipts and get no chips. They aren't
removed, so they still apply when that person signs in again.

### Applied filters

Each applied filter appears as a chip below the page title, describing the condition in words, for example
**Receipt Date between Sep 1, 2026 – Sep 30, 2026**, **Amount greater than $100.00** or
**Status contains Open, Needs Attention**. The badge on the funnel icon shows how many there are.

![three applied-filter chips below the page title](/img/receipts/table/filter-chips.png)

Custom field filters get chips too, named after the field, for example **Payment method contains Credit card**,
**Reimbursable equals Yes** or **Tip greater than $5.00**.

![custom field filter chips below the page title, above the two receipts that match them](/img/receipts/table/custom-field-filter-chips.png)

* To remove one filter, click the **x** on its chip. The table goes back to the first page.
* To remove them all, click **Reset filter** in the toolbar. This also sets the date field picker back to
  **Receipt Date**.

## Filtering by Month

The month stepper is the quickest way to look at one month of receipts. Its label shows what the date filter is
doing:

* the month and year, for example **September 2026**, when the table is filtered to one whole month;
* **All time** when there's no filter on that date field;
* **Custom** when there's a different kind of filter on it, such as **Greater than** or a range that isn't exactly one
  month. The chip below the title spells out what it is.

The arrows either side (**Previous month** and **Next month**) step one month back or forward. From **All time** or
**Custom**, they step from the current month, so **Previous month** shows last month.

Click the label (tooltip **Filter by month**) to open the month panel.

![the month panel with a year, a grid of months and the This month, Last month and All time shortcuts](/img/receipts/table/month-stepper-panel.png)

* Use the arrows beside the year (**Previous year** and **Next year**) to change year, then click a month.
* **This month** and **Last month** jump straight to those months.
* **All time** removes the date filter.

Picking a month filters the chosen date field to that month, from the 1st to the last day, and replaces any other
filter you had on that field. It shows up as a **Between** chip like any other filter.

:::tip
A month picked with the stepper, including **This month**, stays on that month after the calendar moves on. For a
filter that always shows the current month, use **Within current month** in the filter dialog instead.
:::

### Choosing the date field

By default the month stepper filters on **Receipt Date**. Click the date field picker next to it to switch to
**Resolved Date** or **Added At**. A check mark shows the current choice.

![the date field picker listing Receipt Date, Resolved Date and Added At](/img/receipts/table/date-field-picker.png)

Switching fields doesn't remove a filter you already set on the previous field: its chip stays, and the stepper
starts describing the new field instead. Remove the old filter from its chip if you no longer want it.

## Configuring Columns

Open **More actions** and choose **Configure Columns** to open the **Configure Table Columns** dialog.

![the Configure Table Columns dialog listing each column with a checkbox and drag handle](/img/receipts/table/configure-columns.png)

* Check a column to show it, or uncheck it to hide it. At least one column has to stay visible, so the last checked
  box can't be unchecked.
* Drag a column by its handle to change its position.
* Custom field columns carry a **Custom** badge. A newly created custom field is added to the end of the list,
  hidden.

Click the check mark (**Save column configuration**) to apply your changes, or the **X** to cancel. The circular arrow
(**Reset column configuration**) puts the built-in columns back in their default order and hides the Comment and
custom field columns; click the check mark to keep the result.

The **Actions** column isn't in the list. It's always last, and its buttons depend on your permissions.

## Selecting Receipts

Each row has a checkbox. The checkbox in the header selects every receipt on the current page. Changing page, sorting
or changing the filters clears the selection, so a bulk action only ever applies to receipts you can see.

![three receipts selected, with the Start Queue button and the Selected Receipt summary showing](/img/receipts/table/selected-receipts.png)

Selecting receipts unlocks:

* the [Selected Receipt summary](#selected-receipt-summary), which appears above the table as soon as one receipt
  is selected;
* **Bulk Status Update** in the **More actions** menu (see [below](#bulk-status-update));
* **Delete Selected Receipts** in the **More actions** menu (see [Delete Selected Receipts](#delete-selected-receipts));
* **Start Queue**, once more than one receipt is selected. It offers **View Mode**, and **Edit Mode** if you hold
  **Update Receipts** (`group.receipts.update`), then opens the receipts one by one in the order you selected them.
  See [Receipt Queue](./04-receipt-queue.md).

## Bulk Status Update

Bulk Status Update changes the status of every selected receipt at once, and can leave the same comment on each.

1. Select the receipts.
2. Open **More actions** and choose **Bulk Status Update**.
3. Choose a **Status**. It starts on **Resolved**.
4. Optionally, type a **Comment**, for example how the receipts were settled.
5. Click the check mark to save, or the **X** to cancel.

![the Bulk Status Update dialog with Status set to Resolved and a comment](/img/receipts/table/bulk-status-update.png)

The table updates the receipts' **Status** and **Resolved Date** in place, and they stay selected. Bulk Status Update
needs **Update Receipts** (`group.receipts.update`) in the group of every selected receipt.

The new status also affects each receipt's items and shares, and its **Resolved Date**, the same way as changing the
status on the receipt form:

| New status | Items and shares | Resolved Date |
| --- | --- | --- |
| **Resolved** | All set to Resolved | Set to the current date and time (a receipt that already has one keeps it) |
| **Declined** | All set to Resolved | Cleared |
| **Draft** | All set to Draft | Cleared |
| **Open** | Unchanged | Cleared |
| **Needs Attention** | Unchanged | Cleared |

Because items and shares are never set back to Open, moving a receipt from Resolved or Draft back to Open leaves its
shares as they are. Edit the receipt to reopen them (see [Shares](./02-managing-receipts.md#shares)).

If you enter a comment, it's added to every selected receipt as a comment from you.

## Delete Selected Receipts

Delete Selected Receipts deletes every selected receipt at once.

1. Select the receipts.
2. Open **More actions** and choose **Delete Selected Receipts**.

   ![the More actions menu with 3 selected and Delete Selected Receipts highlighted](/img/receipts/table/bulk-delete-menu.png)

3. The **Delete Receipts** dialog asks, for example, "Are you sure you would like to delete 3 selected receipts? This
   action is irreversible." Click the check mark to delete them, or the **X** to cancel.

   ![the Delete Receipts confirmation dialog](/img/receipts/table/bulk-delete-confirm.png)

When every receipt is deleted, a message says how many, for example "3 receipts successfully deleted". Either way, the
selection is cleared and the table reloads. Deleted receipts can't be restored.

The menu item appears when you hold **Delete Receipts** (`group.receipts.delete`) in the group of at least one
selected receipt. You can only select receipts on the current page, so you can delete at most one page of receipts
at a time.

### When some receipts can't be deleted

Each receipt is checked on its own, in the group it belongs to. On the [All group](#the-all-group), a selection can mix
receipts you may delete with ones you may not. Receipt Wrangler deletes the receipts it can and leaves the others.

When that happens, a **Some receipts could not be deleted** dialog says how many were deleted, for example "Deleted 2
of 3 receipts.", and lists each receipt that wasn't, by name, with the reason:

* "You do not have permission to delete this receipt": you don't hold **Delete Receipts** in that receipt's group, or
  the receipt no longer exists, for example because someone else deleted it first.
* "Error deleting receipt": something went wrong while deleting that receipt. Try again, and ask an administrator to
  check the logs if it keeps happening.

![the Some receipts could not be deleted dialog naming one receipt that wasn't deleted](/img/receipts/table/bulk-delete-result.png)

Click **Close** (the **X**) to close the dialog. The receipts that were deleted are gone from the table, and the ones
that weren't stay where they were.

## Selected Receipt Summary

While at least one receipt is selected, the **Selected Receipt summary** card shows what is owed between you and the
other people on those receipts:

* **Users Owe Me** lists the people who owe you, for example "Jordan Rivera - $77.78". If nobody does, it reads
  "Nobody owes me!".
* **I Owe** lists the people you owe. If you owe no one, it reads "Phew, I don't owe anything!".

Only **Open** shares count, and only between you and someone else: shares charged to other people on receipts you
paid, and shares charged to you on receipts someone else paid. If you and another person owe each other across the
selection, the card shows the difference. Resolved and Draft shares, and plain items, aren't counted. See
[How shares work](./02-managing-receipts.md#how-shares-work).

## Receipt Summary

The Receipt Summary is a block of totals for the receipts in the table. It's off by default. Someone with
**Update Group** (`group.update`) turns it on in the group's **Group Receipt Settings** tab (see
[Group Receipt Settings](../groups/05-group-receipt-settings.md#receipt-summary)). In its **Receipt Summary** section they check
**Show the receipt summary** and choose:

* **Summary position**: **Below the table** (the default) or **Above the table**;
* **Break down by status**: the statuses that get a row of their own;
* **Currency Fields to Total**: currency custom fields to total alongside the amount.

Everyone in the group sees the same summary.

![the Receipt Summary under a table showing 5 of 11 receipts, with totals for all 11](/img/receipts/table/receipt-summary.png)

The first row, **All Receipts**, gives the number of receipts, their **Total** amount, and a total for each chosen
currency field (**Tip** in the example above). Below it is one row per chosen status, for example
**Open Receipts (3 receipts)**. A status with no matching receipts still has a row, greyed out, so the block keeps its
shape as you filter.

The summary covers every receipt that matches your current filters, not just the page you're looking at. In the
example above, the table shows 5 receipts per page, but the summary totals all 11 September receipts. It updates when
you change the filters.

When the summary is shown above the table, it appears between the page title and the Selected Receipt summary.

### On the All group

The All group has no summary settings of its own, so it uses the settings of one of your groups that has the summary
turned on. A note above the totals names it, for example "Using the summary configuration from Household.". If more
than one of your groups has the summary turned on, a **Summary configuration:** picker lets you choose which group's
settings to use. The totals still cover the receipts from all your groups.

## Exporting Receipts

To export, open **More actions** and choose **Export all receipts**. Your browser downloads a file named `data.zip`.

The export contains every receipt that matches your current filters, across all pages, in the table's current sort
order. To export one month, pick it with the month stepper first. You need **Read Receipts** (`group.receipts.read`),
and only receipts you're allowed to see are included.

The zip holds two CSV files.

`receipts.csv` has one row per receipt:

| Column | Contents |
| --- | --- |
| Id | The receipt's ID. |
| Added At | The date the receipt was added. |
| Receipt Date | The date on the receipt. |
| Name | The receipt's name. |
| Paid By | The name of the person who paid. |
| Amount | The receipt total, as a plain number. |
| Status | The status, in capitals, for example `OPEN` or `NEEDS_ATTENTION`. |
| Categories | The receipt's categories, separated by commas. |
| Tags | The receipt's tags, separated by commas. |
| Resolved Date | The date the receipt was resolved, or empty. |

`items.csv` has one row per item or share on those receipts:

| Column | Contents |
| --- | --- |
| Id | The item's ID. |
| Receipt Id | The ID of the receipt it belongs to. |
| Receipt Name | That receipt's name. |
| Receipt Date | That receipt's date. |
| Name | The item's name. |
| Charged to User | For a share, the person it's charged to. Empty for a plain item. |
| Amount | The item's amount. |
| Status | The item's status, in capitals, for example `OPEN` or `RESOLVED`. |
| Categories | The item's categories, separated by commas. |
| Tags | The item's tags, separated by commas. |

Dates are written as `YYYY-MM-DD`. The export always has these columns, whatever you've chosen in Configure Columns.
Custom field values, comments and images aren't included.

## What the Table Remembers

The table keeps your settings in this browser, so they're still there when you reload the page, sign out, or come
back later:

* the page you're on and the number of items per page;
* the sort order;
* your filters, including custom field filters, the month stepper and the date field it's set to;
* your column configuration;
* on the All group, which group's summary settings you picked.

These settings belong to the browser, not to your account, and they aren't kept separately for each group. The same
filters, sort and columns apply whichever group's table you open, and anyone else who signs in on the same browser
sees them too. On a different browser or device, the table starts with its defaults.

Your selection isn't remembered.

## Permissions

These are group permissions, checked in the group you're viewing. The last two columns show what the built-in group
roles allow.

| To... | You need | Legacy Viewer | Legacy Editor and Legacy Owner |
| --- | --- | --- | --- |
| See the table, filter, sort, export, preview receipts, and see both summaries | **Read Receipts** (`group.receipts.read`) | Yes | Yes |
| Use **Add Receipt** | **Create Receipts** (`group.receipts.create`) | No | Yes |
| Use **Edit** in the **Actions** column, use **Bulk Status Update**, and start a queue in **Edit Mode** | **Update Receipts** (`group.receipts.update`) | No | Yes |
| Duplicate a receipt | **Duplicate Receipts** (`group.receipts.duplicate`) | No | Yes |
| Delete a receipt, and use **Delete Selected Receipts** | **Delete Receipts** (`group.receipts.delete`) | No | Yes |
| Use **Quick Scan** | **Quick Scan Receipts** (`group.receipts.quick-scan`) | No | Yes |
| Use **Poll email(s)** | **Poll Inbound Email** (`group.email.poll`) | Yes | Yes |

Custom field columns and custom field filters also need **Read Custom Fields** (`app.custom-fields.read`), which the
built-in **Legacy User** application role includes. Turning on the Receipt Summary needs **Update Group** (`group.update`).
