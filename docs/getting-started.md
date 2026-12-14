---
title: Getting Started
description: What mooDesk is, what you need before installing it, and a ten-step quick start that ends with a working help desk.
---

# Getting Started

mooDesk is a help desk that runs **inside Moodle**. It is installed as a Moodle local plugin
(`local_moodesk`), with an add-on (`local_moodeskpro`) for the Pro and Enterprise editions:
tickets, replies, attachments and history live in the Moodle database, and
users, roles, notifications and privacy requests use Moodle's own mechanisms. There is no
external service to run and no separate login — every mooDesk screen opens in its own
application shell on top of your Moodle site.

This page is for the **site administrator** installing mooDesk for the first time. It explains
what you need, then walks through ten steps that end with a ticket going through the system
and a green System Health page. For every setting and screen in depth, see
[Installation](./installation), [Configuration](./configuration) and [Features](./features).

::: info Trademark notice
mooDesk is an independent third-party plugin and is not affiliated with or endorsed by
Moodle HQ. Moodle® is a registered trademark of Moodle Pty Ltd.
:::

## Before you start

### What you need

| Requirement | Detail |
|---|---|
| Moodle | 4.5 LTS to 5.3 LTS. Moodle 4.1–4.4 are end-of-life and not supported. |
| Access | A site administrator account. |
| Outgoing mail | Configured and working in Moodle — mooDesk sends its notifications through Moodle's messaging. |
| Cron | Moodle cron running. SLA checks, auto-close, mail ingestion and every other background job depend on it. |
| The plugin package | The mooDesk release ZIP (`local_moodesk-<version>.zip`). For Pro or Enterprise, also the add-on ZIP (`local_moodeskpro-<version>.zip`) and a licence key. |

<!-- TODO: Marketplace listing URLs for local_moodesk and local_moodeskpro, once published -->

Full system requirements (PHP, database versions) are listed under
[Installation](./installation).

### Editions

mooDesk is two plugins. `local_moodesk` on its own is the free **Starter** edition: no licence,
up to 2 agents. **Pro** and **Enterprise** live in the add-on `local_moodeskpro`, installed on top
of `local_moodesk`; its licence key decides which of the two the site runs. There is no edition
setting. The quick start marks the steps that only apply to a paid edition. The number of active
agents comes from the licence, in fixed tiers:

| Edition | Plugins | Agent capacity |
|---|---|---|
| Starter | `local_moodesk` | up to 2 |
| Pro | `local_moodesk` + `local_moodeskpro` | as on the licence: 10, 15, 20 or 25 |
| Enterprise | `local_moodesk` + `local_moodeskpro` | as on the licence: 50, 75 or 100; more than 100 on request |

No edition is unlimited. With the add-on, no agent is ever refused: above the capacity a notice
asks to regularise the licence. See [Configuration → Agents](./configuration#agents).

See [Features](./features) for what each edition includes.

### Who does what

- **Site administrator** — installs the plugins, pastes the licence key, configures settings and
  roles. That is you, for this page.
- **Agents** — the people who work the ticket queue. mooDesk creates a role for them.
- **Requesters** — anyone with a Moodle account. They can open tickets and read published
  knowledge base articles without any extra role.

## The ten steps

Steps 7 and 8 are optional. Times are rough estimates for a first-time setup.

| # | Step | Time |
|---|---|---|
| 1 | [Install the plugin](#_1-install-the-plugin) | 5 min |
| 2 | [Paste the licence](#_2-paste-the-licence) | 3 min |
| 3 | [Roles](#_3-roles) | 5 min |
| 4 | [Departments and categories](#_4-departments-and-categories) | 5 min |
| 5 | [Add your agents](#_5-add-your-agents) | 5 min |
| 6 | [SLA targets and notifications](#_6-sla-targets-and-notifications) | 5 min |
| 7 | [Email ingestion](#_7-email-ingestion-optional-pro) — optional, Pro | 10 min |
| 8 | [Knowledge base](#_8-knowledge-base-optional) — optional | 5 min |
| 9 | [First ticket (smoke check)](#_9-first-ticket-smoke-check) | 5 min |
| 10 | [System Health](#_10-system-health) | 2 min |

## 1. Install the plugin

**Option A — upload the ZIP (recommended).** Go to **Site administration → Plugins → Install
plugins**, drop the release ZIP and confirm. Moodle runs the upgrade.

**Option B — filesystem.** Unzip the package so that the plugin lands at
`{moodle_root}/local/moodesk/` — the directory name **must** be `moodesk`. Then open
**Site administration → Notifications** and confirm the upgrade.

What the install does:

- creates the mooDesk database tables;
- seeds a **General** category and a **General** department;
- creates the **mooDesk Agent** role (short name `mhd_agent`, system context) with the
  capabilities an agent needs;
- registers the scheduled tasks: SLA checks, auto-close, operator alerts and incident retention.

For Pro or Enterprise, install the add-on `local_moodeskpro` the same way **after**
`local_moodesk` (filesystem: `{moodle_root}/local/moodeskpro/`). It adds its own tables,
capabilities and scheduled tasks, and the **mooDesk Pro** settings page.

::: tip You have
mooDesk listed as *Up to date* under **Site administration → Plugins → Plugins overview**
(and **mooDesk Pro**, if you installed the add-on), and a **mooDesk** entry in the site
administration menu.
:::

More detail, including the full list of capabilities and scheduled tasks:
[Installation](./installation). Upgrading a 2.x site: [Upgrading to 3.0.0](./upgrading-to-3-0-0).

<span id="_2-pick-the-edition"></span>

## 2. Paste the licence

The licence decides the edition; there is no edition setting to choose. A fresh install runs
as **Starter**: free, no licence, up to 2 active agents. If that is what you want, skip to
step 3.

For **Pro** or **Enterprise**, the add-on `local_moodeskpro` must be installed (step 1), and
digitalMood issues a licence key for your site. The licence states the plan and the agent
capacity. It is tied to the site URL it was issued for, so a key issued for production will not
activate on a staging copy.

1. Go to **Site administration → Plugins → Local plugins → mooDesk Pro**. In the **License**
   section, paste the key into *Licence key* and save.
2. Open **mooDesk → License** (`/local/moodeskpro/license.php`). The status banner should
   read *Licence is valid*, *Effective
   edition* should show the edition you licensed, and the *Agents* row shows the active agents
   against the capacity on the licence, for example `3 / 15 agents (10 included + 1 block)`.

If the key is malformed, expired, revoked, signed for another site, signed with a key this
version no longer trusts (any licence issued before 2.37.0 shows `untrusted_key`), issued in an
earlier licence format, or does not state a valid agent
capacity for its plan, the License page says which. The site keeps running as Starter and
nothing is lost. Existing customers can ask [support@moodesk.io](mailto:support@moodesk.io) for a
replacement licence. See
[Configuration → License](./configuration#license).

::: tip You have
The edition you intend to run, shown on the License page.
:::

## 3. Roles

mooDesk relies on Moodle roles. The install seeds one; you decide the rest.

- **mooDesk Agent** (`mhd_agent`) — already exists, assignable at system context only. It
  holds `local/moodesk:agent`, `:viewall`, `:reply`, `:addnote`, `:manage` and `:editkb`,
  which is what the *Add agent* screen assigns. Review it under **Site administration →
  Users → Permissions → Define roles** and add capabilities if your agents should do more
  (for example `local/moodesk:managekb` to publish knowledge base articles).
- **Who manages mooDesk?** Departments, categories, agents and System Health need
  `local/moodesk:managedepartment`, `:managecategory`, `:manageagents` and `:viewhealth`;
  reports need `local/moodeskpro:viewreports`, from the add-on. Moodle's built-in **Manager**
  archetype already holds them. If you prefer a
  narrower role, create a *mooDesk Manager* role with exactly those, plus `:managekb`.
- **Requesters need nothing.** Every authenticated user can open a ticket
  (`local/moodesk:submit`), see their own tickets (`:viewown`) and read published articles
  (`:viewkb`).

::: tip You have
At least one account (yours) that can manage mooDesk, and the agent role ready to hand out.
:::

The complete capability table is in [Installation](./installation).

## 4. Departments and categories

Open **mooDesk → Departments** and **mooDesk → Categories** (both are in the *Administration*
group of the mooDesk sidebar).

- **Departments** are routing queues. A ticket belongs to one department, and only that
  department's members can be assigned to it. Start with *General*; add one per team that
  answers tickets (*Academic support*, *IT*, …). Per-department SLA targets are a Pro feature.
- **Categories** classify the subject (*Enrolment*, *Login*, *Grades*, …). They drive filters,
  reports and the knowledge base's *Suggested articles*. The default category is set under
  the plugin's **General** settings.

::: tip You have
The departments your agents will work in and the categories requesters will pick from.
:::

## 5. Add your agents

Go to **mooDesk → Agents → Add agent**, search for a Moodle user and click **Make agent**. That
assigns the **mooDesk Agent** role at system level.

Then put each agent in their department(s) from **mooDesk → Departments → members** (on Pro,
also from the agent's own panel, together with teams). An agent who is in no department and no
team cannot be assigned any ticket, and the agent directory flags this.

**Without the add-on** the limit is 2 agents: at 2, the *Add agent* screen reads
`This site has 2 of 2 agents allowed on Starter.` and the buttons are disabled.

**With the add-on** nothing is refused, even without a valid licence (the capacity is then 2).
Above the capacity every agent keeps
working, agents and administrators see a notice on every mooDesk page, and the License and
System Health pages say *Agent limit exceeded*, until the count is back within the capacity.
Agents given the role through Moodle's own role screens are counted too.

::: tip You have
Your agents listed under **mooDesk → Agents**, each in a department.
:::

## 6. SLA targets and notifications

Go to **Site administration → Plugins → Local plugins → mooDesk**, section **SLA**. Targets
are hours to first response and hours to resolution, per priority. `0` disables the target for
that priority.

A fresh install ships with these defaults:

| Priority | First response | Resolution |
|---|---|---|
| Urgent | 2 h | 8 h |
| High | 8 h | 24 h |
| Normal | 48 h | none |
| Low | 72 h | none |

Adjust them to your service commitments. As a reference, a campus help desk might use
something like 1 h / 6 h for urgent, 4 h / 24 h for high, 16 h / 72 h for normal and
48 h / 240 h for low — but these are a starting point, not a recommendation for every site.

The first response is an agent's **public** reply; internal notes do not stop the clock. The
resolution clock pauses while a ticket is *Pending* (waiting on the requester).

**Notifications** (section **Notifications** on the same page): keep *requester on reply*,
*assignee on assignment*, *agents on new ticket* and *SLA breach* switched on. They are sent
through Moodle's messaging, so the site's outgoing mail must work.

**Automation** (section **Automation**): *Auto-close resolved tickets after N days* is `0` by
default, which means resolved tickets are never closed automatically. A value such as `7` is a
common choice.

::: tip You have
SLA indicators on the queue and breach notifications to the right people.
:::

Every setting, with its default: [Configuration](./configuration).

## 7. Email ingestion (optional, Pro) <Badge type="tip" text="Pro" />

Skip this step on Starter. On Pro and Enterprise, mooDesk can turn a mailbox into tickets: new
mail opens a ticket, and a reply to a mooDesk notification lands on its ticket.

1. Create a dedicated IMAP mailbox with a **least-privilege account used by nothing else**.
   The password is stored as a Moodle plugin setting, like every other plugin setting.
2. In the add-on's settings (**Site administration → Plugins → Local plugins → mooDesk Pro**),
   section **Email Ingestion**: enable it, then enter host, port,
   connection security, user and folder, and choose how the mailbox signs in: its password, or
   OAuth 2.0 for Gmail / Google Workspace and Microsoft 365.
3. In **Inbound sender authentication**, choose a **Provider profile** before you expect any
   ticket by email: *Gmail / Google Workspace* with the authentication server identifier your
   provider writes, or *Other mail server* with the identifier and the assertion that your
   server strips forged authentication headers. With the default profile, *None*, **no ticket
   is created from email**: every new message is refused, kept in the refused-mail audit and
   not turned into a ticket later, and System Health shows an *Email ingestion* incident.
   Replies to open tickets are not affected. Leave **Email reply authentication** and *Sender
   authenticity for new tickets* at their defaults for now.
   [Integrations → Sender authentication](./integrations#sender-authentication) explains the
   profiles and when to tighten the policy; System Health shows whether your mail provider
   gives mooDesk enough information to do so.
4. Run the `process_incoming_email` task once from **Site administration → Server → Tasks →
   Scheduled tasks**, and send a test mail to the mailbox.

::: warning Microsoft 365 / Exchange Online mailboxes need OAuth 2.0
Exchange Online no longer accepts passwords over IMAP. Connect a Microsoft 365 mailbox with
OAuth 2.0, through a Moodle OAuth 2 service set aside for mail, on Moodle 4.5.5, 5.0.1 or
later. The steps are in [Integrations → Microsoft 365](./integrations#microsoft-365-exchange-online).
:::

::: tip You have
A mail-borne ticket in the queue, with the sender as requester.
:::

## 8. Knowledge base (optional)

Go to **mooDesk → Articles → New article**. Write one article for your most common question,
set its audience to *Everyone* and click **Publish** (publishing needs
`local/moodesk:managekb`). Open **mooDesk → Knowledge** to see the reader. Then start a new
ticket with a matching subject: *Suggested articles* offers the article before the ticket is
sent.

Articles with the *Agents only* audience are internal procedures that requesters never see.
On Pro, agents can also insert an article into a reply, start an article from a ticket, and
articles can be translated, rated and reported on.

If you do not want a knowledge base at all, switch off *Knowledge base enabled* in the
plugin's **General** settings; the screens and the suggestions disappear, and any articles are
kept.

::: tip You have
One published article, and the suggestion working on the New ticket form.
:::

## 9. First ticket (smoke check)

Run one ticket through the whole lifecycle, using two accounts.

**As a requester** (any user): **mooDesk → New ticket** — subject *Smoke test*, category
*General*, a line of text, submit. The ticket is created as *Open* with *Normal* priority.
Agents receive a notification if *agents on new ticket* is on.

**As an agent:**

1. Open **mooDesk → Tickets**. The ticket is listed under *Unassigned*. Open it — it opens in a
   drawer over the list; use *Open full page* for the standalone view.
2. Assign it to yourself and set the status to *In progress*.
3. Post a **Public Reply** ("Looking into it"), then an **Internal Note** ("smoke check —
   ignore").
4. Set the status to *Resolved*.

**As the requester again:** open the ticket. The reply is there; the internal note is **not**.

::: danger If the requester can see the internal note
Stop and [report it](./support). That is a defect, not a setting.
:::

The ticket will auto-close after the number of days set in step 6, or you can close it now.

::: tip You have
Proof that submitting, routing, replying, note visibility and the status flow work on this site.
:::

## 10. System Health

Open **mooDesk → System health** (`/local/moodesk/health.php`, capability
`local/moodesk:viewhealth`).

- The banner should read *Everything is working* and every source card *No problems*.
  Anything mooDesk absorbed in the last 24 hours — a notification that failed to send, a
  webhook delivery, an IMAP error, a scheduled task failure, a knowledge base write, an
  unexpected failure in the interface — is listed here with first/last seen and an
  *Acknowledge* / *Resolve* pair.
- **Entitlement** shows `agents / limit` for the effective edition; *Within limit* is what you
  want to see.
- **Inbound mail retention**, with the add-on, shows when the retention sweep last ran and the two policies in
  force.
- **Mailbox connection**, once email ingestion is set up, names the mail server, its
  encryption and how the mailbox signs in.

Come back here first whenever something feels off.

::: tip You have
A green health page — and the habit of opening it.
:::

## Where to go next

| Need | Page |
|---|---|
| Requirements, capabilities, scheduled tasks | [Installation](./installation) |
| Moving a 2.x site to 3.0.0 | [Upgrading to 3.0.0](./upgrading-to-3-0-0) |
| Every setting and its default | [Configuration](./configuration) |
| What each edition includes; tickets, queue, knowledge base | [Features](./features) |
| Email ingestion and webhooks | [Integrations](./integrations) |
| REST API (Enterprise) | [API](./api) |
| Something is not working | [Troubleshooting](./troubleshooting) · [FAQ](./faq) |
| Report a bug or ask for a feature | [Support](./support) |

---

*Verified against mooDesk 3.0.4.*
