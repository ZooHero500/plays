---
title: "Grok Bot vs Claude Duet: a team of Bots vs one proactive agent (checked Nov 30, 2026)"
description: "Grok Bot vs Claude Duet, from official docs: multiple named Bots and phone calls vs a waitlisted research-preview agent on Claude Pro, Max, and Ultra. Every row links to its source."
slug: "grok-bot-vs-claude-duet"
date: 2026-11-30
---

# Grok Bot vs Claude Duet: a team of Bots vs one proactive agent

Both are always-on agents with a cloud computer. **Grok Bot vs Claude Duet** is still a useful search, because the products are built differently. Grok Bot is a set of named Bots that share one persistent computer, can run [routines](/blog/grok-bot-routines/), and can [place phone calls](/blog/grok-bot-phone-calls/) in the US ([Grok Bot docs](https://docs.x.ai/grok-bot), [phone calls](https://docs.x.ai/grok-bot/chat-and-collaboration)). Claude Duet is a research-preview agent inside the Claude account you already use: one main thread, a morning brief, and approval before it sends a message, pays, signs, or deletes ([Claude Duet product page](https://claude.com/product/claude-duet), [Get started](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)).

If you were comparing Grok Bot to Claude's *task* agent, that is a different product: [Grok Bot vs Claude Cowork](/blog/grok-bot-vs-claude-cowork/).

Disclosure: Plays (grokbotplays.com) is an unofficial directory of Grok Bot setups. It is not affiliated with xAI, Cursor, or Anthropic, and nobody paid for this page. Every vendor fact below links to the vendor's own page. Anything we could not confirm there is marked **unverified**. We did not run the same job on both products.

## At a glance

| | Grok Bot | Claude Duet |
| --- | --- | --- |
| Made by | Official docs still live at docs.x.ai; current product pages are branded SpaceXSI ([docs](https://docs.x.ai/grok-bot)) | Anthropic ([product page](https://claude.com/product/claude-duet)) |
| Shape | Several named Bots that can work together and share one cloud computer ([docs](https://docs.x.ai/grok-bot)) | One proactive agent, with optional channels that share the same memory ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |
| Access (this check) | On The X Subscription, included with Premium, Super, and Ultra, not Plus or Free ([x.ai pricing](https://x.ai/pricing), [X Subscription docs](https://docs.x.ai/x-subscription/grok-bot)) | Research preview for Pro, Max, and Ultra plans in the US, India, Indonesia, Brazil, and Japan. Not on Enterprise yet ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |
| Waitlist | Official getting-started and plan pages we checked do not describe a waitlist for included plans | Yes. Access is in waves; you need an invitation from the waitlist or from a Duet user ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |
| Model | Official overview pages describe Bots, not a single public model name you pick per chat (**unverified** as a one-line model claim) | Runs on Claude Opus 5.5; you can't choose a model during the preview ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet), [product page](https://claude.com/product/claude-duet)) |
| Scheduled / standing work | Routines on a schedule or on Slack, GitHub, email, webhook, and other documented event triggers ([routines docs](https://docs.x.ai/grok-bot/skills-routines-and-automations)) | A morning brief and check-ins through the day. Help says it checks connected accounts at set intervals ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)). A full event-trigger matrix like Grok Bot routines is **unverified** |
| Phone calls | Yes, in the US, from the desktop and phone apps, with approval before each call ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)) | Official help says it does not make phone calls or send text messages to other people. It can send email from connected accounts with your approval ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |
| Watch or take over the computer | You can see computer use in the transcript, and you can take over a live phone call ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)) | Help says you can't watch it work in its browser or take over the browser ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |
| Price, this check | Premium $30/mo, Super $100/mo, Ultra $200/mo on [x.ai/pricing](https://x.ai/pricing). Teams starts at $30+/user/month on that page | Included with Pro, Max, and Ultra at no extra cost during the research preview. Pro is $20/mo, or $17/mo billed annually; Max $100/mo; Ultra $200/mo ([Claude pricing](https://claude.com/pricing), [help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)) |

## Where Grok Bot fits

Choose Grok Bot when you want more than one standing role, a computer that already has your logins, and work that should start on a schedule or an event. Official docs describe Bots handing work to each other and sharing one persistent cloud computer ([docs](https://docs.x.ai/grok-bot)).

Public setups that show that pattern:

- A chief of staff that reads Slack, email, Notion, and Stripe, then briefs you and rebuilds slides ([play](/play/david-carbutt-cos-slides-stripe/)).
- Content and leads Bots under one chief of staff, with a hard rule that nothing publishes or sends unless the owner says so ([play](/play/derek-schatz-content-leads-cos/)).
- xAI's own pattern for running several teams from one project channel ([play](/play/official-multiple-teams/)).

If the job is a US phone call — booking a table, moving a reservation, checking an order — that is documented for Grok Bot and not for Claude Duet. See [Grok Bot phone calls](/blog/grok-bot-phone-calls/).

## Where Claude Duet fits

Choose Claude Duet when you already live in Claude and want one proactive assistant that starts the day with a brief, works in the connectors you already set up, and stays on one thread. Official help says memory, skills, and connectors from the Claude app are there from the first message, finished files show up in a Make tab, and it is designed to ask before it sends a message, makes a payment, signs a document, or deletes anything ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet), [product page](https://claude.com/product/claude-duet)).

The same help page is explicit about preview limits: no model picker, no browser takeover, no phone or SMS to other people, some Slack limits, and no Personal Finance. Some actions stay off-limits even with your approval, including trading securities, moving money between accounts, or accessing someone else's account.

Access is the other constraint. As of this check, Duet is a waitlisted research preview in five countries, on Pro, Max, and Ultra only, and not on Enterprise yet ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)). Anthropic's introduction post is dated October 21, 2026 ([Introducing Claude Duet](https://claude.com/resources/articles/claude-duet)).

## How to choose

- **You want several named Bots, event-triggered routines, or US phone calls, and you already pay for The X Subscription Premium or higher:** Grok Bot.
- **You want one Claude-native agent with a morning brief, and you already have (or will buy) Claude Pro or higher in a supported country:** start with the [Duet waitlist](https://claude.com/product/claude-duet). Do not assume you can use it today.
- **You want a one-off finished file inside Claude, not an always-on teammate:** look at [Claude Cowork](/blog/grok-bot-vs-claude-cowork/), not Duet.
- **You are mapping the broader market:** start with [Grok Bot alternatives](/blog/grok-bot-alternatives/) and [Grok Bot pricing](/blog/grok-bot-pricing/).

## What we could not verify

- Side-by-side quality, speed, or cost per finished brief or deck. We did not run the same task on both products.
- How long the Claude Duet waitlist takes, or when Enterprise access will ship. Official help only says invitations go out in waves and Enterprise is planned for later.
- Whether every Grok Bot plan path (for example a Cursor Teams seat versus The X Subscription) matches the Premium / Super / Ultra table on [x.ai/pricing](https://x.ai/pricing). Team and enterprise access is documented separately ([teams docs](https://docs.x.ai/grok-bot/teams-and-enterprises)).
- Whether Claude Duet has added browser takeover, phone calls, or a public event-trigger list since the help article we fetched, which was marked updated this week.

## FAQ

### Is Claude Duet the same as Claude Cowork?

No. Official pages treat them as separate products. Cowork is a task mode you start for a finished deliverable ([Cowork help](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)). Duet is a proactive, always-on agent in a research preview ([Duet help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)). Full Cowork comparison: [Grok Bot vs Claude Cowork](/blog/grok-bot-vs-claude-cowork/).

### Can I use Claude Duet today if I already pay for Claude Pro?

Only if you are in a supported country and you have received an invitation. Official help says joining the waitlist does not guarantee a date ([help](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)).

### Does Grok Bot also work while I am away?

Yes. Official FAQ says work runs on the cloud computer, and closing the app or laptop does not stop a background turn or routine ([FAQ](https://docs.x.ai/grok-bot/faq)).

### Where can I see real Grok Bot setups?

This site collects public setups as plays. Start with [Grok Bot for business](/blog/grok-bot-for-business/) or the [use cases guide](/guides/grok-bot-use-cases/).
