---
title: "Grok Bot connectors: official apps, how to add them, and what they can access (checked Nov 23, 2026)"
description: "Grok Bot connectors from official docs: how to add an app in Connect apps, what Gmail, Slack, Notion, Google, and other documented apps can do, plus custom MCP connectors."
slug: "grok-bot-connectors"
date: 2026-11-23
---

# Grok Bot connectors: how to connect apps, and what they can do

A Grok Bot connector, called an **app** in the official docs, gives a Bot a structured way to work with a service such as Gmail, Notion, or Slack. Official docs say apps are more reliable than clicking through a website when one exists, and that you should use the browser for services without an app, or for visual workflows an app does not expose ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

_Last checked 2026-11-23._

> **Every play links to its source.** Most plays link to the X post they came from; others link to GitHub, LinkedIn, YouTube, x.ai, a blog, or similar. Open the source to check the original before you copy a setup.

Plays is an unofficial directory of Grok Bot setups, not affiliated with xAI or Cursor. The table below lists only apps the official docs describe on this date. It is not a complete catalog. Third-party connector directories are not used as a source. Anything we could not confirm in official docs is marked **unverified**.

## How to add an app

Official steps ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)):

1. Open **Connect apps** from the sidebar, or follow an in-chat Connect card. In the mobile app, tap your avatar on the top left and choose Connect apps.
2. Browse or search for the app, then add it.
3. When Grok Bot asks you to Authorize or Authenticate, finish the provider login in your browser.
4. If sign-in doesn't finish, choose Reconnect on the app, or Reopen on the in-chat card. Finish the sign-in within about 10 minutes, or start again.
5. Confirm the app appears under Installed.

In chat, type `@` to attach the app to the task. Installed is not the same as signed in. If the Bot says an app is missing, open the app and choose Authenticate (Authorize on the phone) if it shows Needs auth or Disconnected.

You can also ask a Bot to add an app, for example “Add the Linear app.” The Bot searches the catalog, installs the app, and shows a Connect card when you still need to sign in. The app's tools are ready from your next message ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

## Rules that apply to every app

From the same official page:

- Apps belong to the account you used to sign in to Grok Bot, and a connected app is available to every Bot you run. A teammate's Team Bot asks before it uses your accounts.
- OAuth tokens are held on Cursor's connector backend. The Bot invokes tools without receiving those tokens. App logins stay off the computer.
- An app can do only what the authorized account can already do in that service. It cannot raise your access or change sharing.
- A team admin can block an app. The app then shows Disabled by team admin. Blocking the app does not block that service's website; closing that second path takes Network Controls, which is Enterprise only.
- When a Bot removes an app for you, everything the app added goes with it and you are signed out. Apps your team requires can't be removed.

Some apps can connect more than one account, such as two Notion workspaces: open the app in Connect apps, choose **Add Another Account**, give it a label, and tell the Bot which label to use. If you do not see that control, the app connects one account at a time. Gmail is one of the one-at-a-time apps ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

## What official docs say specific apps can do

This table is a dated reading of [Use the computer and apps](https://docs.x.ai/grok-bot/computer-and-apps). If the official page disagrees later, use that page.

| App | What official docs say it can do | Limits called out in the docs |
|---|---|---|
| Gmail | Search and read mail, draft and send, and apply labels on the connected mailbox. Drafts keep your Gmail signature, and the Bot leaves the sign-off to it. | One mailbox at a time. Disconnect the current mailbox to authorize another. Disconnect Gmail if a Bot should not use that mailbox. |
| Slack | Posts as the Slack user you connected, not as a separate bot you have to invite, and only in channels that user can post in. | To use another workspace, connect that workspace. This is separate from a Slack message that starts a [routine](/blog/grok-bot-routines/). |
| Google Calendar | Read calendars you can see, create and update events, check free time, and respond to invitations on calendars you can edit. | Cannot change Google Meet waiting-room or host controls, and cannot add a Zoom link through the Zoom add-on. |
| Google Drive | Search and read files the connected account can open. | Finding and opening files uses Drive, not the Sheets or Docs app. |
| Google Sheets | Read and edit cells in spreadsheets the connected account can edit. | A file shared as Viewer stays view-only. |
| Google Docs | Edit a Doc's content in place. | If only Drive is connected, the Bot adds the Docs app, with a Connect card if needed, before it turns to the browser. |
| Notion | Official overview and computer docs treat Notion as a first-party app, and it can connect a second account. | A full action-by-action list for Notion is **unverified** on this page; the docs use it as an example, not a complete capability sheet. |
| Stripe | A connected payments app. | The connection ends a fixed time after sign-in, however often it is used, so you need to reconnect it from time to time. |
| X (plugin) | Needed to read your own DMs, bookmarks, home timeline, or who liked your posts. Public X posts can be searched without connecting X. | Needs X API credits on your X developer account. |
| Microsoft Power BI | List workspaces, reports, and datasets, and render a report or one of its pages as images. Every Power BI tool only reads. | Work or school Microsoft account only. Rendering needs Premium, Embedded, or Fabric capacity, and the tenant setting that allows exporting reports as image files. |
| Google BigQuery | Query datasets the connected Google account can read. | A company Google admin block uses the same review path as other Google apps. A team admin can supply the team's own Google OAuth client. |
| Databricks Genie | Ask Genie questions in natural language against data that member's Databricks account can query. | A team admin must register OAuth and enter workspace details before members can connect. |
| Asana | Works in the workspaces and projects your Asana account can open. | No admin setup required, per the docs. |
| Vanta | Connects a Vanta account. | Pick the account region at first sign-in: United States, Europe, or Australia. The wrong region will not find the account. |
| Shop Pay | A wallet. After you connect and sign in to Shop, the Bot can check out with Shop Pay on Shopify stores. | Official docs point to their payment / vault guidance for how checkout approval works. |
| 1Password | A connected password manager, under Password Managers in Connect apps. | Official docs say 1Password does not fill payment cards. One 1Password account cannot be connected to two Grok Bot accounts at once. |
| Linear | Official docs use “Add the Linear app” as the example of asking a Bot to install from the catalog. Linear, GitHub, Sentry, and PagerDuty can also start a routine when an event happens. | Those event triggers are Cursor account integrations, and official docs say they are separate from the Slack or GitHub apps and may need their own connection ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)). |

The **Email** app is different: it gives your Bots their own address instead of connecting a mailbox you already have. That is covered in [Grok Bot email](/blog/grok-bot-email/).

Official getting-started copy also names Granola, Microsoft Teams, and custom MCP or API tools as everyday connections ([Grok Bot](https://docs.x.ai/grok-bot)). The computer-and-apps page mentions Outlook alongside Gmail when discussing mail, and it lists SharePoint, OneDrive, and Teams in Microsoft admin-approval notes. Adapter, Robinhood, Intercom, and Postiz appear only as apps that, on some phone versions, must be connected on a computer. What each of those apps can do, beyond being listed, is **unverified** here.

A company Google or Microsoft account can block the connection until an admin reviews or approves Grok Bot. Retrying in another browser does not clear that block ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

## Custom connectors and MCP servers

A Bot can add an MCP server that is not in the catalog, by URL or by a command that runs on its computer. A server started by a command is available to your other Bots too. Adding a server on a private network, or one that uses a private certificate authority, asks for your approval first ([computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

To add one yourself on desktop, choose **Add a custom connector** at the bottom of Connect apps. Official types are:

- **Remote HTTPS**: a Server URL, with optional HTTP headers and an OAuth Client ID (a Client Secret field appears once you enter a client ID).
- **Command**: a Command and its Arguments.

If your team admin's MCP policy blocks the server, it can't be saved.

## Real setups that use connected apps

These are author-shared setups, not official tutorials:

- A chief of staff that reads Slack, email, Notion, and Stripe, then briefs you and rebuilds slides ([play](/play/david-carbutt-cos-slides-stripe/)).
- Keep context portable in GitHub markdown and Notion databases ([play](/play/khemaridh-github-notion-context/)).
- A Slack workspace for bot automations, with a channel per set of related workflows ([play](/play/anndiego-slack-workspace-bot-team/)).
- An author who had the Bot sign up and log in to Slack through its own email address in the browser, so teammates who do not pay for Grok Bot could talk to it. Whether that still works, and whether it is supported, is **unverified**; official docs describe the Slack *app*, which posts as the Slack user you connected ([play](/play/lucasimpllc-grok-bot-in-slack-via-email-login/)).
- An author who said they set up a Shopify store through the Bot's Shopify connector. Official docs document Shop Pay checkout on Shopify stores, not a full “Shopify store setup” connector, so the exact app used is **unverified** ([play](/play/steven-ryan-shopify-store-connector/)).

If the next step is turning a connected-app workflow into something you can rerun, see [Grok Bot skills](/blog/grok-bot-skills/) and [Grok Bot routines](/blog/grok-bot-routines/). New to the product? Start with [how to use Grok Bot](/guides/how-to-use-grok-bot/).

## What we could not verify

- A complete, official list of every app in Connect apps. The catalog is inside the product and changes. Third-party “full lists” were not used as sources.
- A full capability sheet for Notion, Granola, Microsoft Teams, Outlook, GitHub, Shopify, Adapter, Robinhood, Intercom, or Postiz. Those names appear in official docs, but this page only repeats what the docs actually specify.
- How long a Stripe connection lasts, in days or hours. Official docs only say it ends a fixed time after sign-in.
