# plMail documentation

The handbook. [README](https://github.com/karatektus/pl_mail/blob/main/README.md) says what plMail is and gets you to a running
instance; this covers everything after that — every feature and how to use it, how to
install it on whatever you have, how to register the Google and Microsoft applications
it talks to, and how the parts work underneath.

Mirrored to the [GitHub wiki](https://github.com/karatektus/pl_mail/wiki), which is
generated from these files. Edit them here; browser edits to the wiki are overwritten by
the next mirror.

| If you want to | Start at |
|---|---|
| Use a feature | [Using plMail](#using-plmail) |
| Install or run it | [Installing and running](#installing-and-running) |
| Connect Gmail, Outlook or a CalDAV server | [Providers](#providers) |
| Understand or extend the internals | [How it works](#how-it-works) |

---

## Using plMail

One page per area. Each ends with links into [How it works](#how-it-works) for the
mechanism behind it.

| Page | What it covers |
|---|---|
| [Mail](Features-Mail) | Reading, threads, labels, search and its operators, snooze, attachments, composing, signatures, emoji and inline images, scheduled send, read receipts, drafts, undo send |
| [Accounts and aliases](Features-Accounts) | Adding Gmail, Outlook and IMAP accounts, sending aliases, per-account settings |
| [Account health](Features-Health) | What is broken and what fixes it, reconnecting an account without losing its mail, the two ways push breaks |
| [Templates](Features-Templates) | Reusable messages, the folder tree that mirrors your accounts, variables for recipient, sender, signature and dates, inserting one while composing |
| [Filters](Features-Filters) | Condition trees, actions, the plain-English restatement, applying a rule to mail that already arrived |
| [Workspaces](Features-Workspaces) | Arranging the panes: splits side by side and above and below, the pane menu, the keyboard, saved workspaces, the Layout menu and edit mode |
| [Calendar](Features-Calendar) | The four views and the time grid, creating and editing events, recurrence, editing one occurrence, the calendar pane |
| [Invitations and events from mail](Features-Calendar-Invitations) | RSVP, events extracted from invitations and from ordinary prose, proposals, Happening Soon |
| [Reminders](Features-Calendar-Alerts) | Setting alerts, how they are delivered, what a fresh install needs before they arrive |
| [Connected calendars](Features-Calendar-Sync) | Subscribing to Google, Microsoft and CalDAV calendars, two-way sync, ICS import, export and feed subscriptions, duplicate meetings |
| [Sharing and booking](Features-Calendar-Sharing) | Share links and what each reveals, appointment pages, how a booking arrives |
| [Tasks](Features-Tasks) | Your task lists beside the mail: My Day, steps, repeats, reminders, files, and two-way sync with a CalDAV server |
| [Contacts](Features-Contacts) | The address book: your own contacts and synced ones side by side, editing, duplicates and merging, vCard and CSV import and export |
| [Files and integrations](Features-Integrations) | Attaching from and saving to Drive, Photos, OneDrive, Dropbox, Nextcloud, OpenCloud, Immich, Paperless-ngx and WebDAV |
| [Security](Features-Security) | Changing your password, two-factor authentication, recovery codes, remembered devices, app passwords, sessions |
| [Encryption](Features-Encryption) | Your OpenPGP keys, the recovery phrase, known devices, importing and exporting keys, what a password reset does to them |
| [Other clients](Features-Clients) | Connecting a JMAP client, per-app passwords, the PWA and browser notifications |
| [Appearance](Features-Appearance) | Themes, custom colours and background, what a list row shows, typeface and text size, per-pane density, import and export, language |
| [Administration](Features-Admin) | Users and roles, switching an account off, enabling integrations, monitoring, queues and the version chip |

## Installing and running

| Page | What it covers |
|---|---|
| [Docker Compose](Install-Docker) | The supported path, start to finish |
| [Platform notes](Install-Platforms) | Linux, Windows via WSL2, macOS, and NAS boxes |
| [Unraid](Install-Unraid) | One plMail container beside a Postgres container, from Community Applications |
| [Behind a reverse proxy](Install-Reverse-Proxy) | TLS, `APP_PUBLIC_URL`, `TRUSTED_PROXIES`, and what breaks without them; the paths to let through an SSO gateway such as Pangolin or Authentik |
| [Configuration reference](Install-Configuration) | Every environment variable, what it does and what happens if it is wrong |
| [Backup and restore](Install-Backup-Restore) | What to back up, the encryption key, and restoring onto a new host |
| [Configuration backup](Install-Config-Backup) | Carrying an install's settings and credentials to another one, as one encrypted file |
| [Upgrading](Install-Upgrading) | Migrations run on boot, what that means, and how to tell which build is running |
| [Demo mode](Install-Demo-Mode) | Hosting a public demo: throwaway mailboxes, scripted mail, and what it switches off |
| [Troubleshooting](Install-Troubleshooting) | Health checks, the queue, logs, and the failures that have actually happened |

## Providers

Each page names the exact console, the exact checkboxes and the exact redirect URIs.

| Page | What it covers |
|---|---|
| [Google](Providers-Google) | Cloud project, OAuth client, scopes for mail and calendar, Pub/Sub for Gmail push, calendar watch channels and domain verification |
| [Microsoft](Providers-Microsoft) | Azure app registration, redirect URIs, delegated permissions, tenant choice, Graph subscriptions |
| [IMAP and SMTP](Providers-Imap-Smtp) | Plain mailboxes, IDLE, and the settings servers disagree about |
| [JMAP](Providers-Jmap) | Stalwart, Fastmail and other JMAP servers: mail, calendars and contacts over one login, sending through the server, and push |
| [CalDAV](Providers-Caldav) | Discovery, app passwords, and the servers that have been tested |
| [CardDAV](Providers-Carddav) | Address books from Nextcloud and other servers: suggestions while writing, editing, and two-way sync |
| [ICS feeds](Providers-Ics-Feeds) | Subscribing to a published calendar by URL, and why some addresses are refused |
| [Single sign-on](Providers-Oidc) | Signing in to plMail through Authentik, Keycloak or another OpenID Connect provider: setup, account linking, and auto-creation |

## How it works

Deeper than [CONTRIBUTING](https://github.com/karatektus/pl_mail/blob/main/CONTRIBUTING.md)'s notes, and aimed at somebody auditing
or extending plMail rather than running it.

| Page | What it covers |
|---|---|
| [Architecture](Internals-Architecture) | The layers, what lives where, and the rules that keep it that way |
| [Mail ingest](Internals-Mail-Ingest) | The pipeline from provider to database, threading, categorisation |
| [The calendar model](Internals-Calendar-Model) | JSCalendar in jsonb, projected columns, occurrences, recurrence and overrides |
| [The sync engine](Internals-Calendar-Sync-Engine) | The driver contract every provider implements, push channels, deduplication |
| [AI assistance](Internals-Ai-Assist) | The optional model features: what is off by default, and why the vector design avoids pgvector |
| [Event extraction](Internals-Event-Extraction) | How an invitation and how a sentence become a calendar entry |
| [Folders and labels](Internals-Folders-And-Labels) | A folder is a place and a label a tag: the model, the folder actions on IMAP, and the steps still to come |
| [JMAP](Internals-Jmap) | What is implemented, what is deliberately not, and the id spaces |
| [Security model](Internals-Security-Model) | Encryption at rest, the secrets file, tokens, and what a public link can reach |

Client authors should also read
[Client development](Client-Development), which is the protocol-level reference.

---

## Conventions in these pages

- **Commands** are given as you would run them against a Compose deployment:
  `docker compose exec php php bin/console <command>`. Drop the prefix if you run plMail
  directly.
- **Settings paths** are written as `Settings → Calendar → Connected calendars`.
- **A "things that bite" section** at the end of a page collects the traps — the failure
  whose cause is not obvious from the symptom. They are there because they happened.


---

*This page is generated from [`docs/README.md`](https://github.com/karatektus/pl_mail/blob/main/docs/README.md). Edit it there — changes made here are overwritten on the next push to `main`.*
