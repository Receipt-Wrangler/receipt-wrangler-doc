# Permissions Reference

This page lists every permission Receipt Wrangler recognizes. These are the building blocks you toggle
on and off when [creating a role](./02-managing-roles.md#permissions).

Permission keys follow the pattern `scope.domain.action` (sometimes with a sub-domain, e.g.
`app.receipt-processing-settings.read`). The scope is either `app` for
[application permissions](#application-permissions) or `group` for
[group permissions](#group-permissions). Most domains are split into the granular
`create` / `read` / `update` / `delete` actions, with a few standalone actions for things that don't
fit that pattern.

## Application permissions

These belong to **application** roles and govern what a person can do across the whole installation.

### User Management

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Users | `app.users.create` | Create new user accounts. |
| Read Users | `app.users.read` | List and look up user accounts. |
| Update Users | `app.users.update` | Edit user profiles, reset passwords, and convert dummy users. |
| Delete Users | `app.users.delete` | Delete users individually or in bulk. |

### AI

| Permission | Key | What it allows |
| --- | --- | --- |
| Create AI Prompts | `app.prompts.create` | Create new AI prompt definitions. |
| Read AI Prompts | `app.prompts.read` | View the AI prompt library. |
| Update AI Prompts | `app.prompts.update` | Edit existing AI prompts. |
| Delete AI Prompts | `app.prompts.delete` | Remove AI prompts. |

### Catalog

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Categories | `app.categories.create` | Create new categories. |
| Read Categories | `app.categories.read` | List and look up categories. |
| Update Categories | `app.categories.update` | Edit existing categories. |
| Delete Categories | `app.categories.delete` | Remove categories. |
| Create Tags | `app.tags.create` | Create new tags. |
| Read Tags | `app.tags.read` | List and look up tags. |
| Update Tags | `app.tags.update` | Edit existing tags. |
| Delete Tags | `app.tags.delete` | Remove tags. |
| Create Custom Fields | `app.custom-fields.create` | Create new custom field definitions. |
| Read Custom Fields | `app.custom-fields.read` | List and look up custom fields. |
| Update Custom Fields | `app.custom-fields.update` | Edit an existing custom field's name, description, and select options. The field's type can never be changed. |
| Delete Custom Fields | `app.custom-fields.delete` | Remove custom field definitions. |

### System

| Permission | Key | What it allows |
| --- | --- | --- |
| Read System Settings | `app.system-settings.read` | View system settings. |
| Update System Settings | `app.system-settings.update` | Edit system settings. |
| Restart Task Server | `app.system-settings.restart-task-server` | Restart the background task worker. |
| Create Receipt Processing Configs | `app.receipt-processing-settings.create` | Add new OCR/AI processing configurations. |
| Read Receipt Processing Configs | `app.receipt-processing-settings.read` | View and test OCR/AI processing configurations. |
| Update Receipt Processing Configs | `app.receipt-processing-settings.update` | Edit OCR/AI processing configurations. |
| Delete Receipt Processing Configs | `app.receipt-processing-settings.delete` | Remove OCR/AI processing configurations. |
| Create System Email | `app.system-emails.create` | Add inbound email integrations. |
| Read System Email | `app.system-emails.read` | View and test inbound email integrations. |
| Update System Email | `app.system-emails.update` | Edit inbound email integrations. |
| Delete System Email | `app.system-emails.delete` | Remove inbound email integrations. |
| Read System Tasks | `app.system-tasks.read` | Inspect the system-wide activity log. |
| Import Configuration | `app.imports.run` | Restore or seed the system from a configuration export. |

### Group Management

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Groups | `app.groups.create` | Create new groups. |
| Read All Groups | `app.groups.read` | List and look up groups across the system, including ones you are not a member of. |
| Update Group System Settings | `app.groups.update-settings` | Edit system-level settings on any group. |
| Delete Any Group | `app.groups.delete` | Permanently delete any group in the system, including ones the calling user is not a member of. Intended for cleaning up abandoned or accidentally created groups; pairs with Read All Groups. |

### Security

| Permission | Key | What it allows |
| --- | --- | --- |
| Create API Keys | `app.api-keys.create` | Issue API keys for yourself. |
| Read API Keys | `app.api-keys.read` | List your own API keys. |
| Read Any API Key | `app.api-keys.read-any` | List API keys belonging to other users. |
| Update API Keys | `app.api-keys.update` | Edit your own API keys. |
| Delete API Keys | `app.api-keys.delete` | Revoke your own API keys. |
| Delete Any API Key | `app.api-keys.delete-any` | Revoke API keys belonging to other users. |
| Create OIDC Providers | `app.oidc-providers.create` | Register a new OpenID Connect identity provider users can sign in with. See [OIDC Providers](../system-settings/05-oidc-providers.md). |
| Read OIDC Providers | `app.oidc-providers.read` | View configured OpenID Connect identity providers. Client secrets are never returned. |
| Update OIDC Providers | `app.oidc-providers.update` | Edit a configured OpenID Connect identity provider, including its provisioning and account-linking behavior. |
| Delete OIDC Providers | `app.oidc-providers.delete` | Remove an OpenID Connect identity provider. Accounts linked to it lose the ability to sign in with it. |

### Access Control

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Roles | `app.roles.create` | Create new application or group roles. |
| Read Roles | `app.roles.read` | List roles and view the permission catalog (required to open **Manage Roles**). |
| Update Roles | `app.roles.update` | Edit existing roles. |
| Delete Roles | `app.roles.delete` | Remove roles. |

### Account

These cover a person's own data, and are held by ordinary users so everyone can manage their own
account.

| Permission | Key | What it allows |
| --- | --- | --- |
| Read Notifications | `app.notifications.read` | View your own notifications and unread count. |
| Delete Notifications | `app.notifications.delete` | Dismiss your own notifications. |
| Read User Preferences | `app.user-preferences.read` | View your own user preferences. |
| Update User Preferences | `app.user-preferences.update` | Edit your own user preferences. |
| Read Own Account | `app.account.read` | Read your own profile, claims, groups, and app data. |
| Update Own Account | `app.account.update` | Edit your own profile. |
| Delete Own Account | `app.account.delete` | Delete your own account. |

### Receipts

| Permission | Key | What it allows |
| --- | --- | --- |
| Search Receipts | `app.receipts.search` | Search across receipts you can access. |

### Reports

| Permission | Key | What it allows |
| --- | --- | --- |
| Access Reports | `app.reports.read` | Open the report builder and view saved report templates. |
| Save Report Templates | `app.reports.create` | Save a new report template. |
| Update Report Templates | `app.reports.update` | Change an existing report template. |
| Delete Report Templates | `app.reports.delete` | Remove a report template. |
| Duplicate Report Templates | `app.reports.duplicate` | Copy a report template. |
| Generate Reports | `app.reports.generate` | Generate and download reports. |

Each reporting action also has an **"…All"** counterpart that performs the same action on **any**
template, bypassing the per-group access ceiling (`group.reports.read`) and the per-template
restrictions on a role:

| Permission | Key | What it allows |
| --- | --- | --- |
| Read All Report Templates | `app.reports.readAll` | View every report template, bypassing per-group access and per-template restrictions. |
| Create Reports For Any Group | `app.reports.createAll` | Save templates against any group, bypassing the group-access requirement on create. |
| Update All Report Templates | `app.reports.updateAll` | Update any template, bypassing per-group access and per-template restrictions. |
| Delete All Report Templates | `app.reports.deleteAll` | Delete any template, bypassing per-group access and per-template restrictions. |
| Duplicate All Report Templates | `app.reports.duplicateAll` | Duplicate any template, bypassing per-group access and per-template restrictions. |
| Generate All Reports | `app.reports.generateAll` | Generate any template, bypassing per-group access and per-template restrictions. |

For how these combine with the group permission and the per-template matrix, see
[Reporting permissions](../reporting/05-reporting-permissions.md).

## Group permissions

These belong to **group** roles and govern what a member can do **inside a single group**.

### Group

| Permission | Key | What it allows |
| --- | --- | --- |
| View Group | `group.view` | See the group, its members, and metadata. |
| Update Group | `group.update` | Edit group name, settings, and receipt-handling configuration. |
| Delete Group | `group.delete` | Permanently delete the group. |
| Add Group Members | `group.members.create` | Add members to the group. |
| Update Group Members | `group.members.update` | Change a member's group role. |
| Remove Group Members | `group.members.delete` | Remove members from the group. |
| Assign Member Categories & Tags | `group.members.grants.update` | Assign which categories and tags an individual member can see, within the limits of their group role. |
| Poll Inbound Email | `group.email.poll` | Trigger an inbound email poll for the group's inbox. |

### Receipts

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Receipts | `group.receipts.create` | Upload images and create receipts. |
| Read Receipts | `group.receipts.read` | Read, list, and export receipts. |
| Update Receipts | `group.receipts.update` | Edit receipts and update status in bulk. |
| Delete Receipts | `group.receipts.delete` | Remove receipts. |
| Duplicate Receipts | `group.receipts.duplicate` | Create a copy of an existing receipt. |
| Magic Fill Receipts | `group.receipts.magic-fill` | Run AI-powered data extraction on a receipt image to pre-fill fields. |
| Quick Scan Receipts | `group.receipts.quick-scan` | Use the Quick Scan flow to rapidly capture and create receipts. |
| Read Receipt History | `group.receipts.history.read` | View the change history of receipts in this group. Also requires Read Receipts. See [Receipt History](../receipts/05-receipt-history.md). |
| Create Comments | `group.comments.create` | Add comments to receipts. |
| Delete Comments | `group.comments.delete` | Remove comments. |

### Dashboards

| Permission | Key | What it allows |
| --- | --- | --- |
| Create Dashboards | `group.dashboards.create` | Create dashboards for the group. |
| Read Dashboards | `group.dashboards.read` | View dashboards. |
| Update Dashboards | `group.dashboards.update` | Edit dashboards. |
| Delete Dashboards | `group.dashboards.delete` | Remove dashboards. |
| Read Widgets | `group.widgets.read` | See the data in Pie Chart dashboard widgets. It's the only widget that uses this permission; see [Widget Types](../groups/02-managing-dashboards.md#widget-types) for what the others need. |

### Reports

| Permission | Key | What it allows |
| --- | --- | --- |
| Read Reports | `group.reports.read` | Generate and download reports over the group's receipts. |

### Activity

| Permission | Key | What it allows |
| --- | --- | --- |
| Read Activities | `group.activities.read` | View the activity feed for the group. |
| Rerun Activities | `group.activities.rerun` | Re-execute a failed or stale activity. |
