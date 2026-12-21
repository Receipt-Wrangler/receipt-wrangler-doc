# System Settings

System settings are where app-wide configurations are stored.

To open system settings, click the avatar menu, and then click **System Settings**, as shown below. It opens on the
first tab your role is allowed to see. The permissions for this tab are described under
[Managing System Settings](#managing-system-settings).

![System Settings](/img/system-settings/system-settings-arrow.png)

## Managing System Settings

Once the user has navigated to the system settings page, they will be presented with the following screen, where they
can view and edit the system settings.

![The top of the System Settings form in view mode, showing the Details section](/img/system-settings/system-settings-form-v7.png)

To change a setting, click the pencil icon next to the page title, make your changes, and click **Save**. Viewing this
page needs the **Read System Settings** permission (`app.system-settings.read`), and changing it needs **Update System
Settings** (`app.system-settings.update`). See the [permissions reference](../roles/04-permissions-reference.md).

## Details

### Enable Local Signup

This field determines whether users can sign up for an account. If checked, users can sign up for an account. Otherwise,
user accounts will need to be created by an administrator.

### Debug OCR

This field determines whether OCR debugging is enabled. When enabled, OCR timing information will be logged, and the
processed image will be stored in the temp directory for debugging purposes. This is primarily for developers.

### Receipt Processing Settings

This field contains the Receipt Processing Settings used by the app globally. Setting this field allows email
integrations to be used, as well as quick scans, and magic fill.

### Fallback Receipt Processing Settings

This field contains the Fallback Receipt Processing Settings used by the app globally. These fallback settings are used
when the primary Receipt Processing Settings fail to process a receipt.

The field stays read-only until **Receipt Processing Settings** has a value. Its list leaves out the settings chosen
there, because the fallback can't be the same as the primary.

### PDF rasterization DPI

This field determines the DPI (dots per inch) used when rasterizing PDF receipts into images for OCR. It defaults to
`300`. A higher value produces a sharper image (better OCR accuracy) at the cost of more memory and processing time. The
value may be `0` (use the default) or between `72` and `1200`.

## Task Server Settings

The task server runs the app's background work, such as Quick Scans and reading receipt emails. This section sets how
much of that work runs at once and how it's prioritized.

The circular arrow next to the section title is the **Restart Task Server** button. It restarts the task server, and
needs the **Restart Task Server** permission (`app.system-settings.restart-task-server`). When the restart finishes,
"Task server restarted successfully" is shown.

### Task Concurrency

This field determines how many background tasks the app processes concurrently across its job queues. It defaults to
`10`, and `0` means one task per CPU core available to the server. Lower it on small instances to reduce memory usage;
raise it on larger instances to process more work in parallel.

### Email polling interval (in seconds)

This field determines how often enabled email integrations are polled for new emails. The default value is 1800 seconds,
or 30 minutes. A new interval takes effect when you save, without restarting the task server.

### Task Queue Configuration

The app processes background work (Quick Scan, email polling, email receipt processing, image cleanup, and system
cleanup) across several named queues. Each queue has a card with a **Priority** field: a relative weight that
determines how much of the available task concurrency a queue receives, so higher-priority queues are favored when work
is contended. The higher the value, the higher the priority. The queues are:

- **Email Polling** — polls configured system emails for new messages.
- **Email Receipt Processing** — processes receipts ingested from email.
- **Email Receipt Image Cleanup (retired)** — no longer used. Temporary file cleanup moved to **System Clean Up**.
- **Quick Scan** — processes Quick Scan requests.
- **System Clean Up** — periodic system maintenance: it expires old sign-in tokens and removes temporary files (see
  [Temporary Files](#temporary-files)).

### Restarting the task server

A new **Task Concurrency** or queue **Priority** only takes effect once the task server restarts. When you save a
change to either, the page shows the warning "Please restart the task server for the changes to take effect." Click
**Restart Task Server** to apply the change; the warning goes away once the restart finishes.

## Time Zone

The **Time Zone** section decides which calendar day a moment in time falls on. 9:00 PM on September 30 in New York is
already October 1 in London, so the same moment can belong to a different day, and even a different month, depending on
the time zone. This setting picks the time zone Receipt Wrangler counts in, and with it what "today" and "this month"
mean.

![The Time Zone section of System Settings, set to UTC](/img/system-settings/time-zone-section.png)

| Field         | What it does                                                    |
|---------------|-----------------------------------------------------------------|
| **Time zone** | The time zone Receipt Wrangler uses for days, months and times. |

- The value is an IANA time zone name, such as `America/New_York` or `Europe/Berlin`. The default is `UTC`.
- A new value takes effect as soon as you save, without a restart. Your own browser switches to it straight away, and
  everyone else's switches the next time they open Receipt Wrangler.

### Changing the time zone

1. Open **System Settings** and click the pencil icon.
2. In **Time Zone**, click the **X** at the end of the **Time zone** field to clear the current zone.
3. Type part of the zone's name, such as `new_york` or `berlin`, and pick it from the list. Names use underscores
   instead of spaces.
4. Click **Save**.

![The Time zone field in edit mode, with new typed in and the matching zones listed below it](/img/system-settings/time-zone-options.png)

You can only pick a zone from the list. It starts with `UTC`, followed by every zone your browser knows.

![The System Settings form in edit mode, with the Time zone field highlighted between the task queue cards and the Currency Format section](/img/system-settings/time-zone-location.png)

### What follows the time zone

- **When a receipt was added or resolved.** The web app shows **Added At** and **Resolved Date** in this time zone,
  and a filter on either one matches whole days in this time zone. The same goes for the **Added At** and
  **Resolved Date** columns of an [export](../receipts/03-receipts-table.md#exporting-receipts).
- **System task times.** **Started At** and **Ended At** on the [System Tasks](../system-tasks.md) page, and the
  filters on them.
- **Today and this month.** The receipts table's [month stepper](../receipts/03-receipts-table.md#filtering-by-month),
  [Within current month](../receipts/03-receipts-table.md#within-current-month), the date a new receipt starts with,
  and report presets such as **This month** and **Last month** all count from today's date in this time zone. So do
  dashboard widgets that use these filters.
- **Reports.** The dates a report's period covers, how **Added At** and **Resolved Date** are grouped into days and
  months, `{{generatedAt}}`, and the time on the "Generated" line at the bottom of a report. When a report's
  **Date field** is **Added At** or **Resolved Date**, the hint under it names the time zone, for example
  "Resolves to … on Added At (America/New_York)". See [Report Builder](../reporting/02-report-builder.md#parameters).
- **Prompts.** `@currentYear` is the current year in this time zone. See [Prompts](./03-prompts.md).

### What doesn't follow the time zone

A receipt's **Date** (**Receipt Date** in the table and filters) and the values of **Date**
[custom fields](../custom-fields/01-overview.md) are calendar days, not moments in time. Receipt Wrangler stores the
day you pick, and shows and filters it as that day whatever this setting says. Changing the time zone never moves a
receipt to a different date.

### An example

A receipt is added at 9:00 PM on September 30 in New York. In UTC, that's 1:00 AM on October 1.

- With **Time zone** set to `UTC`, a **Last month** report on **Added At**, run in October, leaves the receipt out. In
  UTC it was added in October.
- With **Time zone** set to `America/New_York`, the same report includes it, because it was added on September 30.

If the report's **Date field** is **Receipt Date** instead, the time zone makes no difference. The receipt's date is
whatever day was entered on it.

Set **Time zone** to where you and your groups are, so that a receipt added late in the evening counts on the day it was
added.

### The mobile app

The mobile app doesn't use this setting yet. It shows times, such as when a receipt was added, in the phone's own time
zone, and its month filter starts from the phone's own today. If the phone is in a different time zone from this
setting, something that happened late in the evening can show on a different day in the mobile app than in the web app.
Which receipts a filter matches is still decided by Receipt Wrangler using this setting.

## Currency Format

### Previews

This shows a quick preview of how the currency will be displayed throughout the app.

### Symbol Display

This field determines what the currency symbol is. By default, this value is "$", it can be changed to any
string, such as "USD", "CAD", "£", or even an empty string, etc.

### Symbol Position

Symbol position determines where the currency symbol is placed. The options are:

- Start, f.ex $ 100.50
- End f.ex 100.50 $

### Thousandths Separator

This field determines what the thousandths separator is. The options are:

- , (Comma), f.ex 1,000
- . (Dot) f.ex 1.000

### Decimal Separator

This field determines what the decimal separator is. The options are:

- , (Comma), f.ex 100,50
- . (Dot) f.ex 100.50

### Hide Decimal Places

This field determines whether the decimal places are hidden or not. If checked, the decimal places will be hidden,
otherwise they will be shown.

## Session

The **Session** section sets how long someone can be away from Receipt Wrangler before they have to log in again. It
applies to both the web app and the mobile app.

![The Session section of System Settings, set to stay signed in for 1 day](/img/system-settings/session-section.png)

| Field                  | What it does                                                               |
|------------------------|----------------------------------------------------------------------------|
| **Stay signed in for** | How long a signed-in user can be inactive before they must log in again.   |
| **Unit**               | **Hours** or **Days**.                                                     |

- The value is a whole number. The default is 24 hours, which the form shows as **1** **Days**.
- The allowed range is 1 to 720 hours, or 1 to 30 days.

This is an inactivity window, not a fixed session length. While someone uses the app, their session keeps renewing
itself, so anyone who comes back within the window is still signed in. Only someone who has been away longer than the
window has to log in again. Lower it for tighter security, or raise it so people stay signed in longer.

Saving a new value doesn't sign anyone out. Each session switches to the new value the next time it renews.

:::note
Changing **Unit** doesn't convert the number. If you switch **1** **Days** to **Hours**, the setting becomes 1 hour, so
check both fields before you save.
:::

MCP connectors have their own sign-in lifetime, [Connector sign-in lasts](#connector-sign-in-lasts), in the MCP Server
section. The **Session** setting doesn't affect it.

Whether the web app's sign-in cookies are sent only over HTTPS is set separately, under [Cookies](#cookies).

## Cookies

The web app keeps people signed in with browser cookies. The **Cookies** section decides whether those cookies are
marked secure, so that browsers only send them over HTTPS.

![The Cookies section of System Settings, with Use secure cookies (HTTPS only) unchecked](/img/system-settings/cookies-section.png)

| Field                               | What it does                                                        |
|-------------------------------------|---------------------------------------------------------------------|
| **Use secure cookies (HTTPS only)** | Marks every cookie Receipt Wrangler sets as secure. Off by default. |

- **Turn it on** if people reach Receipt Wrangler at an `https://` address, including when a reverse proxy in front of
  it handles HTTPS. Browsers then never send the sign-in cookies over an unencrypted connection.
- **Leave it off** if anyone reaches Receipt Wrangler over plain `http://`, such as a home-network name or a bare IP
  address like `http://192.168.1.50`. Browsers refuse secure cookies over HTTP, so nobody using that address could
  log in.

A new value takes effect as soon as you save, without a restart. People who are already signed in switch over the next
time their session renews.

![The System Settings form in edit mode, with the Use secure cookies (HTTPS only) checkbox highlighted between the Session and Server sections](/img/system-settings/cookies-location.png)

### The HTTP warning

If you check **Use secure cookies (HTTPS only)** on a page that was opened over `http://`, a warning appears under the
box:

> This page was loaded over HTTP. If you save with secure cookies on, browsers will drop the login cookies on HTTP
> connections: you will be signed out, and nobody reaching Receipt Wrangler over HTTP will be able to log back in until
> it is turned off again.

![The Cookies section in edit mode, with the box checked and the HTTP warning below it](/img/system-settings/cookies-http-warning.png)

The warning doesn't stop you from saving. If you see it, uncheck the box, or open Receipt Wrangler at its `https://`
address and turn the setting on from there.

:::warning
Saving secure cookies on while you use Receipt Wrangler over HTTP locks the web app out, for you as well. You're signed
out shortly afterwards, and nobody can log back in to the web app over HTTP until the setting is turned off again. To
get back in, see [Turning secure cookies off without the web app](#turning-secure-cookies-off-without-the-web-app).
:::

### The mobile app

The mobile app doesn't use cookies to stay signed in, so signing in to it with a username and password works whatever
this setting says. Signing in with an [OIDC provider](./05-oidc-providers.md) goes through a browser and does use a
cookie, on a phone as well, so over HTTP that fails too.

### Turning secure cookies off without the web app

If secure cookies are on and you can't log in to the web app, turn the setting off through Receipt Wrangler's API.

You need one of these:

- an [API key](../api-keys.md) whose **Scope** is **Read/Write**, or
- the username and password of an account that can sign in with a password.

The account (or the API key's owner) needs **Read System Settings** (`app.system-settings.read`) and **Update System
Settings** (`app.system-settings.update`). See the [permissions reference](../roles/04-permissions-reference.md).

System settings are saved as a whole. The command below reads the current settings, changes only `secureCookies`, and
sends them back, so nothing else changes. It needs `curl` and `jq`. Set `HOST` to the address you open Receipt
Wrangler at, and `AUTH` to your API key:

```bash
HOST=http://192.168.1.50:8080
AUTH='<your API key>'

curl -s -H "Authorization: $AUTH" "$HOST/api/systemSettings" \
  | jq '.secureCookies = false' \
  | curl -s -X PUT -H "Authorization: $AUTH" -H 'Content-Type: application/json' -d @- "$HOST/api/systemSettings"
```

If you don't have an API key, sign in through the API first and use the token it returns instead. Replace the username
and password with your own, then run the command above:

```bash
HOST=http://192.168.1.50:8080
AUTH="Bearer $(curl -s -X POST "$HOST/api/login/?tokensInBody=true" \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"your-password"}' | jq -r .jwt)"
```

When it works, the command prints the saved settings with `"secureCookies":false`. Log in to the web app again.

## Server

The **Server** section holds the address people use to reach Receipt Wrangler. Sign-in through
[OIDC providers](./05-oidc-providers.md) depends on it.

![The Server section of System Settings, with Server Public URL set to https://receipts.example.com](/img/system-settings/server-section.png)

| Field                 | What it does                                                                          |
|-----------------------|---------------------------------------------------------------------------------------|
| **Server Public URL** | The address people's browsers and phones reach Receipt Wrangler at. Blank by default. |

Enter the origin only: the scheme and the host name, plus the port if there is one. The hint under the field reads
"Origin only, e.g. https://receipts.example.com". The address must:

- start with `http://` or `https://` and include a host name.
- not contain a username or password, as in `https://name:password@receipts.example.com`.

An address that breaks these rules turns the field red, and the settings aren't saved. If you add a path, such as
`/api`, Receipt Wrangler ignores it.

Don't use `localhost`: identity providers send people's browsers back to this address, and on anyone else's computer or
phone, `localhost` points to that device.

![The System Settings form in edit mode, with the Server Public URL field highlighted below the Cookies section](/img/system-settings/server-location.png)

### Redirect URIs

Each OIDC provider's redirect URI is built from this address:

```
{Server Public URL}/api/oidc/{name}/callback
```

`{name}` is the provider's name. For example, with `https://receipts.example.com` and a provider named `keycloak`, the
redirect URI is `https://receipts.example.com/api/oidc/keycloak/callback`. The provider's form shows its redirect URI,
ready to copy into your identity provider. See [The redirect URI](./05-oidc-providers.md#the-redirect-uri).

- You can leave **Server Public URL** blank until you set up OIDC. You can't enable a provider while it's blank, and you
  can't clear it while a provider is enabled.
- If you change it, every provider's redirect URI changes too. Register the new redirect URI with each identity
  provider, or signing in through it fails.

### Why it's separate from the MCP Public URL

The [MCP Server](#mcp-server) section has its own [Public URL](#public-url). In most installs the two hold the same
address, but they're kept apart on purpose. Connected MCP clients are signed in against **Public URL**, so changing it
makes every connected client sign in again. Because **Server Public URL** is a separate setting, you can change it, for
example while you set up OIDC, without disconnecting anyone's MCP clients.

## Temporary Files

When a Quick Scan or an email upload fails, Receipt Wrangler keeps the uploaded file. That way you can retry the upload,
or preview and download the original and enter the receipt by hand. The **Temporary Files** section sets how long those
files are kept.

![The Temporary Files section of System Settings, set to keep failed uploads for 30 days](/img/system-settings/temporary-files-section.png)

| Field                       | What it does                                  |
|-----------------------------|-----------------------------------------------|
| **Keep failed uploads for** | How long the file of a failed upload is kept. |
| **Unit**                    | **Hours** or **Days**.                        |

- The value is a whole number. The default is 720 hours, which the form shows as **30** **Days**.
- The allowed range is 24 to 8760 hours (1 year), or 1 to 365 days.
- As with **Session**, changing **Unit** doesn't convert the number.

The time counts from when the file was uploaded. After that, the file is removed at the next hourly cleanup, and the
**Preview source file** and **Download source file** buttons for that task disappear. A file isn't removed while its
task is still waiting to run or being retried. See [Source files](../system-tasks.md#source-files) on the System Tasks
page.

Successful uploads don't wait for this setting. A successful Quick Scan removes its file right away, and a successful
email upload's file is removed within a few hours.

## MCP Server

Receipt Wrangler can expose itself as an OAuth 2.1-protected [MCP](https://modelcontextprotocol.io/) server, so AI
clients such as Claude can securely read your receipts, groups, and other data. The server is off by default and can be
toggled at runtime — no restart required.

### Enable MCP Server

This field determines whether the MCP server is enabled. It is disabled by default. When enabled, the MCP endpoint is
served at `<Public URL>/mcp`.

### Public URL

This is the externally reachable base URL of your Receipt Wrangler instance (for example,
`https://receipts.example.com`). It is **required** when the MCP server is enabled, and is used to advertise the OAuth
and MCP endpoints to clients. Provide the bare origin (scheme and host); any path is ignored.

### Connector sign-in lasts

This field determines how long a connected MCP client stays authorized before it has to sign in again, in **Hours** or
**Days**. The default is 24 hours, and the allowed range is 1 to 720 hours (30 days). Like [Session](#session), it's an
inactivity window: a client that keeps using the connector stays signed in.

It's kept separate from **Session** on purpose, so a long sign-in window for people doesn't also extend access for
third-party clients.

![The Connector sign-in lasts field in the MCP Server section, set to 1 day](/img/system-settings/mcp-connector-sign-in.png)

## Mobile App Setup

The Receipt Wrangler mobile app, on the
[Google Play Store](https://play.google.com/store/apps/details?id=io.receiptwrangler) and the
[Apple App Store](https://apps.apple.com/us/app/receipt-wrangler/id6475374843), needs your server's address before
anyone can log in. **Mobile App Setup** puts that address in a QR code, so people can scan it with their phone instead
of typing it.

![The Mobile App Setup section with Show login QR code checked and a Mobile Server URL filled in](/img/system-settings/mobile-app-setup-section.png)

| Field                  | What it does                                                                               |
|------------------------|--------------------------------------------------------------------------------------------|
| **Show login QR code** | Shows the setup QR code on the login page and in the **About** dialog. Off by default.     |
| **Mobile Server URL**  | The address the mobile app connects to. It's what goes into the QR code.                   |

**Mobile Server URL** is required while **Show login QR code** is on. Use the full API address, such as
`https://receipts.example.com/api`. The address must:

- start with `http://` or `https://` and include a host name. A path such as `/api` is fine.
- not contain a username or password, as in `https://name:password@receipts.example.com/api`.

Enter the address that people's phones can reach, the same one they would type into the app. Don't use `localhost`: on
a phone, that points to the phone itself.

To turn the QR code on:

1. Open **System Settings** and click the pencil icon.
2. In **Mobile App Setup**, check **Show login QR code**.
3. Enter the **Mobile Server URL**.
4. Click **Save**.

To hide the QR code again, uncheck **Show login QR code** and click **Save**. You can leave the URL filled in.

:::warning
An `http://` address is accepted, for example for a server on your home network, but the phone's connection to it isn't
encrypted. Use `https://` for any server that can be reached from outside your home network.
:::

### Where the QR code appears

When **Show login QR code** is on, the QR code appears in two places:

- **Under the Login form**, below the heading **Set up the mobile app**, with the caption "Scan with your phone to open
  the app and connect it to this server." It's also under the **Sign Up** form when
  [Enable Local Signup](#enable-local-signup) is on.
- **In the [About](../about.md) dialog**, in a **Mobile App** section. Click your avatar, then **About**. Anyone who
  is signed in can open it, so someone already using the web app can set up their phone from there.

![The login page with the Set up the mobile app QR code under the Login button](/img/system-settings/login-page-qr.png)

![The About dialog with the Mobile App section showing the setup QR code](/img/system-settings/about-dialog-mobile-app.png)

### What happens when someone scans it

1. The phone opens the Receipt Wrangler app.
2. The app shows the **Connect to Server** screen with **Server URL** already filled in.
3. The user checks the address and taps **Connect**.
4. The user logs in with their username and password as usual.

Scanning never connects or logs in on its own. The user always sees the address and taps **Connect** themselves. If
the app is already logged in, scanning doesn't change anything.

:::tip
The **Server URL** field on the app's **Connect to Server** screen has its own scan button (**Scan server QR code**). It
reads this setup QR code, or any QR code that holds just a server URL.
:::

### What's in the QR code

The QR code holds only the server URL. It never contains usernames, passwords or tokens.

It's a `receiptwrangler.io/app/setup` link with your **Mobile Server URL** added after a `#`. Browsers don't send the
part after `#` to receiptwrangler.io, so the address stays on the phone.

Anyone who can open your login page can see the QR code, and so your **Mobile Server URL**. Don't turn it on if that
address should stay private.
