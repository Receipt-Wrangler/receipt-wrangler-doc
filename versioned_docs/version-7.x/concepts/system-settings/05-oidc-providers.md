# OIDC Providers

OIDC providers let people log in to Receipt Wrangler with an account they already have somewhere else, such as a
Keycloak or Authentik server you run, or Google. An administrator registers each provider once. After that, the login
page shows a **Log in with** button for each enabled provider, for example **Log in with Keycloak**.

Receipt Wrangler's server does the whole sign-in exchange with the provider. Browsers and the mobile app never see the
provider's tokens or your client secret. They only ever hold a normal Receipt Wrangler session.

## Before You Start

Set **Server Public URL** in the **Server** section of
[System Settings](./01-system-settings.md#server). It's the address people use to reach Receipt Wrangler, such as
`https://receipts.example.com`, and Receipt Wrangler builds each provider's redirect URI from it:

```text
{Server Public URL}/api/oidc/{Name}/callback
```

For example, a provider named `keycloak` gets `https://receipts.example.com/api/oidc/keycloak/callback`.

- A provider can't be enabled until **Server Public URL** is set.
- While any provider is enabled, **Server Public URL** can't be cleared.
- Use the address people actually open in their browser, and that the mobile app connects to. A sign-in that starts
  on one address and comes back to another fails with "That sign-in attempt expired. Please try again."

## Opening OIDC Providers

Click your avatar, choose **System Settings**, then select the **OIDC Providers** tab.

![the System Settings page with the OIDC Providers tab highlighted](/img/oidc-providers/system-settings-tab.png)

To see the tab, your application role needs **Read OIDC Providers** (`app.oidc-providers.read`). See
[Permissions](#permissions) for the rest. The built-in **Legacy Admin** role includes all four OIDC provider
permissions and **Legacy User** includes none.

## The Providers List

![the OIDC Providers list with an enabled Keycloak provider and a disabled Authentik provider](/img/oidc-providers/providers-list.png)

| Column | What it shows |
| --- | --- |
| **Name** | The provider's display name. Click it to open the provider. |
| **Issuer** | The provider's issuer URL. |
| **Status** | **Enabled** or **Disabled**. |
| **Actions** | **Edit OIDC provider** (pencil) and **Delete OIDC provider** (bin). Each needs its own permission, and the column is hidden if you have neither. |

The list is sorted by **Name** and shows 50 providers per page. Click a column heading to sort by it.

## Adding a Provider

1. Click **Add OIDC Provider** above the list. The **Add OIDC Provider** dialog opens.
2. Fill in the **Details** section. See the table below.
3. Choose the **Sign-in behavior** options.
4. Click the check mark (**Save**).

You see "OIDC provider created", and the provider is added to the list. Then open it again to copy its
[redirect URI](#the-redirect-uri) into your provider.

### Details

The **Details** section identifies the provider and holds what it gave you.

![the Details section of the Add OIDC Provider dialog, filled in for a Keycloak provider](/img/oidc-providers/add-provider-details.png)

| Field | What it does |
| --- | --- |
| **Name** | A short ID used in the provider's sign-in URLs and its redirect URI, such as `keycloak`. Use lowercase letters, numbers and dashes, starting and ending with a letter or number, up to 64 characters. `login`, `callback`, `link`, `exchange` and `connections` are reserved. It can't be changed after the provider is created. |
| **Display Name** | The name people see, as in **Log in with Keycloak**. |
| **Client ID** | The client ID your provider gave you. |
| **Client Secret** | The client secret your provider gave you. It's stored encrypted and never sent back to the browser. |
| **Issuer URL** | The provider's issuer, such as `https://accounts.google.com`. It must use `https://`, except for a provider on the same machine as Receipt Wrangler (`localhost`). See [Finding the issuer URL](#finding-the-issuer-url). |
| **Scope** | The scopes Receipt Wrangler asks for, separated by spaces. It starts as `openid profile email`, and it must include `openid`. |

The **Name** becomes part of the redirect URI you register at the provider. That's why it can't be changed: a new name
would no longer match, and every sign-in would fail at the provider.

If the **Name** is already used by another provider, or the **Issuer URL** starts with `http://` for a host other than
`localhost`, the provider isn't saved. The dialog stays open and doesn't show a message, so check those two fields.

### Sign-in behavior

The **Sign-in behavior** section decides who can sign in with the provider.

![the Sign-in behavior section of the Add OIDC Provider dialog, with Enabled checked](/img/oidc-providers/add-provider-sign-in.png)

| Field | What it does | Default |
| --- | --- | --- |
| **Enabled** | Shows the provider's **Log in with** button and lets people sign in with it. Turn it off to hide the provider without losing its settings. | On |
| **Create accounts for new users** | Creates a Receipt Wrangler account the first time someone signs in with an identity it hasn't seen. When it's off, that person is refused. See [What happens on a first sign-in](#what-happens-on-a-first-sign-in). | Off |
| **Link to existing accounts by username** | On a first sign-in, attaches the identity to the Receipt Wrangler account whose username matches the provider's username. See [Linking by username](#linking-by-username). | Off |

**Enabled** is checked when the dialog opens. If **Server Public URL** isn't set yet, uncheck it, or set the URL first.
Otherwise the provider isn't saved: the dialog stays open and doesn't show a message.

### The redirect URI

Your provider needs the exact redirect URI for this provider. Receipt Wrangler shows it, read-only, once the provider
has been saved: click the provider's name or its pencil in the list, and look under the **Details** fields.

![the Redirect URI under a provider's Details fields, with the copy button next to it](/img/oidc-providers/redirect-uri.png)

Until **Server Public URL** is set, it shows an `http://localhost:8081` address, which won't work at the provider.

If your provider asks for the redirect URI before it gives you a client ID and secret, type it in from the formula in
[Before You Start](#before-you-start): your **Server Public URL**, then `/api/oidc/`, the **Name** you'll give the
provider, then `/callback`. Once you've saved the provider, open it and check that the **Redirect URI** it shows matches
what you registered, character for character.

Click **Copy redirect URI** (the copy icon) to copy it. You see "Redirect URI copied". If your browser can't copy, for
example because Receipt Wrangler is served over plain `http://`, you see "Could not copy the redirect URI. Select it
and copy it manually."

The redirect URI follows **Server Public URL**. If you change **Server Public URL** later, every provider's redirect
URI changes with it, and you have to update each one at the provider.

### What happens on a first sign-in

Receipt Wrangler remembers each person by the provider and the provider's ID for them (the `sub` claim). Once someone
has signed in, or connected the provider from their profile, every later sign-in goes straight to the same account.
Changing their name, username or email at the provider doesn't move them to another account.

The first time an identity signs in, Receipt Wrangler checks these in order:

1. **Link to existing accounts by username** is on, and an account has exactly the provider's username: the identity
   is attached to that account.
2. **Create accounts for new users** is on: a new account is created.
3. Neither: the sign-in is refused with "No Receipt Wrangler account is linked to that identity. Sign in and connect
   it from your profile, or ask an administrator."

A new account is set up like this:

| Setting | Value |
| --- | --- |
| **Username** | The provider's username (`preferred_username`). If that's missing, the part of the email before the `@`. If that's missing too, the provider's **Name**, a dash and the provider's ID for the person. It's lowercased, and anything other than letters, numbers, `.`, `_` and `-` is removed. |
| **Displayname** | The person's name at the provider (`name`). If that's missing, the username. |
| **Password** | None that anyone knows. See [Accounts without a password](#accounts-without-a-password). |
| **App Role** | The [default application role](../roles/01-overview.md#default-roles), the same as for someone who signs up. |
| **Groups** | The same as for someone who signs up: normally their own **My Receipts** group, plus **All**. |

**Create accounts for new users** works whether or not [Enable Local Signup](./01-system-settings.md#enable-local-signup)
is on.

If the username Receipt Wrangler works out is already taken, it doesn't make up a different one. The sign-in is refused
with "An account with that username already exists. Sign in with your password and connect the provider from your
profile." That's usually the same person, who already has an account. They should
[connect the provider](#connecting-an-existing-account) instead.

### Linking by username

**Link to existing accounts by username** is off by default, and the dialog warns: **Only enable this for a provider
you control.**

It only matches usernames, and the standard behind OIDC doesn't promise that a username belongs to the same person
forever. Some providers let people change their username, and hand an old one to someone new. With this option on,
anyone who can get a matching username at the provider is signed in to the matching Receipt Wrangler account, which
could be `admin`.

:::warning
Only turn on **Link to existing accounts by username** for a provider where you decide who gets which username, such as
your own Keycloak or Authentik server. Never turn it on for a public provider.
:::

The match is exact, including capitals, and it only happens on a first sign-in. Dummy users are never matched.

People with an existing account don't need this option. They can
[connect the provider from their profile](#connecting-an-existing-account), which is safe because they prove who
they are by being signed in.

## Setting Up the Client at Your Provider

Each provider names these settings differently, but you need the same things from all of them:

1. Create an OpenID Connect client, also called an application, of the kind that has a client secret. Providers call
   this a confidential client or a web application. It must use the authorization code flow.
2. Add the provider's [redirect URI](#the-redirect-uri) to the client's allowed redirect URIs. Providers compare it
   character for character, so copy it once the provider is saved. If you have to register it first, build it from the
   formula in [Before You Start](#before-you-start) and check it after saving.
3. Allow the scopes in the provider's **Scope** field. `openid` is required. `profile` and `email` supply the username,
   name and email.
4. Copy the client ID and client secret into Receipt Wrangler.

Receipt Wrangler also sends a PKCE challenge and a nonce with every sign-in, and checks the signed ID token the provider
returns. Providers that support OpenID Connect handle these without extra settings.

The claims Receipt Wrangler reads from the ID token are:

| Claim | Used for |
| --- | --- |
| `sub` | Recognizing the person on every sign-in. It's required. |
| `preferred_username` | The username of a new account, and the match for [Linking by username](#linking-by-username). |
| `name` | The display name of a new account. |
| `email` | Shown next to the provider in [Connected accounts](../user-settings.md#connected-accounts), and used for a new account's username when `preferred_username` is missing. |

### Finding the issuer URL

The **Issuer URL** is the address your provider's discovery document sits under. Receipt Wrangler reads that document
at the **Issuer URL** with any slash at the end removed, followed by `/.well-known/openid-configuration`. The
**Issuer URL** itself must match the `issuer` value in that document exactly, including any slash at the end.
Otherwise every sign-in fails with "The sign-in provider reported an error."

| Provider | Issuer URL |
| --- | --- |
| Keycloak | `https://<keycloak host>/realms/<realm name>` |
| Authentik | `https://<authentik host>/application/o/<application slug>/`, with the slash at the end |
| Google | `https://accounts.google.com` |

To check, drop any `/` at the end of the **Issuer URL**, add `/.well-known/openid-configuration`, and open that
address in your browser. For Authentik, that's
`https://<authentik host>/application/o/<application slug>/.well-known/openid-configuration`. Compare its `issuer`
value with what you entered.

## What Users See

### Logging in on the web

The login page shows a **Log in with** button for each enabled provider, below the **Login** button and the word **or**.

![the login page with Log in with Keycloak highlighted under the Login button](/img/oidc-providers/login-buttons.png)

1. Click **Log in with** and the provider's name.
2. Sign in at the provider, if you aren't already signed in there.
3. You're sent back to Receipt Wrangler, which shows "Signing you in..." and then opens your dashboard.

The buttons only appear on the login page, not on the sign-up page. If something goes wrong, you're sent back to the
login page with a message. See [Troubleshooting](#troubleshooting).

### Logging in on the mobile app

The mobile app's login screen has the same **Log in with** buttons. Tapping one opens the provider's sign-in page in
your phone's browser, never inside the app. After you sign in, the browser hands you back to the app, which signs you
in.

The app has to be connected to the same address as **Server Public URL**. For example, if **Server Public URL** is
`https://receipts.example.com`, connect the app to `https://receipts.example.com/api`.

### Accounts without a password

An account created by a provider has no password that anyone knows. Logging in with its username and a password is
always refused with "Invalid credentials.", the same message as a wrong password. Its owner logs in with the provider
instead.

To let the owner log in with a password too, an administrator sets one with **Set password** on the
[Users](../users.md#password-set) page. From then on, the account works both ways, and its owner can disconnect the
provider if they want.

## Connecting an Existing Account

Someone who already has a Receipt Wrangler account connects a provider to it from **User Settings** > **User Profile**
> **Connected accounts**. They click **Connect**, sign in at the provider, and from then on can use either way to log
in. See [Connected accounts](../user-settings.md#connected-accounts).

This is the safe way to attach an existing account, because the person is already signed in. It doesn't depend on
**Link to existing accounts by username** or **Create accounts for new users**.

Connecting or disconnecting a provider needs **Update Own Account** (`app.account.update`), which **Legacy User**
includes. It only works when someone is signed in to the app. An [API key](../api-keys.md) can't connect or disconnect
a provider, whatever its permissions.

## Editing, Disabling and Deleting

### Editing a provider

Click the provider's name, or its pencil (**Edit OIDC provider**). The dialog is titled **Edit** and the provider's
display name, such as **Edit Keycloak**.

- **Name** is read-only.
- **Client Secret** is empty, with the hint "Leave blank to keep the current secret." Type a new secret only to
  replace it.

Click the check mark (**Save**). You see "OIDC provider updated". The change applies to the next sign-in.

If your role has **Read OIDC Providers** but not **Update OIDC Providers**, clicking a name opens the provider read-only,
under the title **View OIDC Provider**.

### Disabling a provider

Edit the provider, uncheck **Enabled**, and save. The list shows it as **Disabled**.

- Its **Log in with** button disappears from the login page and the mobile app.
- It disappears from the list of providers people can connect.
- Signing in with it, connecting it, and confirming an account deletion with it are refused.
- Its settings, and the accounts connected to it, are kept. People can still disconnect it from their profile. Check
  **Enabled** again to bring it back.

People whose account was created by this provider and has no password can't log in while it's disabled, unless
they've also connected another provider that's still enabled. Set a password for them, or enable it again.

### Deleting a provider

Click the provider's bin (**Delete OIDC provider**). A dialog titled **Delete** and the provider's display name asks,
for example: "Are you sure you want to delete Authentik? Anyone who signs in with it will lose that ability, and
accounts created by it may be left without a way to sign in." Click the check mark (**Confirm**). You see "OIDC provider
successfully deleted".

![the Delete Authentik confirmation dialog](/img/oidc-providers/delete-provider-dialog.png)

Deleting a provider deletes its settings and every connection to it. The Receipt Wrangler accounts themselves stay,
with their receipts and groups.

:::warning
An account that was created by the deleted provider still has no password anyone knows. If that was the only provider
its owner had connected, they can't log in: set a password for them on the [Users](../users.md#password-set) page. If
they'd also connected another provider that's still enabled, they can keep logging in with that one.
:::

Adding a provider with the same **Name** again doesn't bring the connections back. Each person has to connect it
again from their profile. Someone whose account was created by the old provider gets "An account with that username
already exists..." if they try **Log in with** first, because their old account still has that username. Set a
password for them, then they log in with it and connect the provider. If they have another provider connected, they
can log in with that one instead.

## Permissions

These are application permissions. See the [Permissions Reference](../roles/04-permissions-reference.md).

| To... | You need | Legacy Admin | Legacy User |
| --- | --- | --- | --- |
| See the **OIDC Providers** tab and open a provider | **Read OIDC Providers** (`app.oidc-providers.read`) | Yes | No |
| Add a provider | **Create OIDC Providers** (`app.oidc-providers.create`) | Yes | No |
| Edit, enable or disable a provider | **Update OIDC Providers** (`app.oidc-providers.update`) | Yes | No |
| Delete a provider | **Delete OIDC Providers** (`app.oidc-providers.delete`) | Yes | No |
| Connect or disconnect a provider on your own account | **Update Own Account** (`app.account.update`) | Yes | Yes |
| Confirm deleting your own passwordless account with a provider | **Delete Own Account** (`app.account.delete`) | Yes | Yes |

Logging in with a provider needs no permission. Setting **Server Public URL** needs **Update System Settings**
(`app.system-settings.update`).

## Troubleshooting

### Messages on the login page

When a sign-in fails, Receipt Wrangler sends you back to the login page and shows one of these messages at the top of
the screen. It never shows the provider's own error text.

| Message | What it means |
| --- | --- |
| No Receipt Wrangler account is linked to that identity. Sign in and connect it from your profile, or ask an administrator. | This identity has never signed in before, and the provider doesn't create accounts. Turn on **Create accounts for new users**, or have the person [connect the provider](#connecting-an-existing-account) to their account. |
| An account with that username already exists. Sign in with your password and connect the provider from your profile. | The provider would create a new account, but the username is taken. See [What happens on a first sign-in](#what-happens-on-a-first-sign-in). |
| That identity is already connected to another account. | **Link to existing accounts by username** found the matching account, but that account is already connected to a different identity at this provider. |
| That sign-in attempt expired. Please try again. | The sign-in took longer than 10 minutes, was already used, or came back to a different address from the one it started on. Check that people use the same address as **Server Public URL**. |
| That sign-in attempt could not be verified. Please try again. | The provider's answer didn't match the sign-in Receipt Wrangler started. Try again. |
| The provider did not return an identity token. | The provider answered with plain OAuth instead of OpenID Connect. Check that **Scope** includes `openid` and that the client is an OpenID Connect client. |
| The sign-in provider reported an error. | The person cancelled or was refused at the provider, the provider couldn't be reached, or the client ID, client secret or issuer URL is wrong. See [Finding the issuer URL](#finding-the-issuer-url). |
| That sign-in provider is not available. | The provider was disabled or deleted. |
| That sign-in request was not valid. | The request back from the provider was incomplete. Try again. |
| Sign in failed. Please try again. | Anything else, such as an error on the Receipt Wrangler server. Check the server's log. |

### Errors at the provider

Some problems stop at the provider's own page and never come back to Receipt Wrangler. The most common is an error
about the redirect URI, because the provider doesn't recognize it. Copy the [redirect URI](#the-redirect-uri) from the
provider's dialog again and compare it with the one registered at the provider, character for character. If you
changed **Server Public URL**, update it at the provider too.

### Messages on the User Profile page

For the messages people see when they connect a provider or confirm an account deletion with one, see
[Connected accounts](../user-settings.md#connected-accounts) and
[Delete Account](../user-settings.md#delete-account).
