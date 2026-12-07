---
title: "Grok Bot memory: how it works, and how to see, fix, or forget what a Bot remembers (checked Dec 7, 2026)"
description: "Grok Bot memory from official docs: what each Bot saves, what all your Bots share, what resets or deletes it, how to import memory from another assistant, and real cleanup setups from Plays."
slug: "grok-bot-memory"
date: 2026-12-07
---

# Grok Bot memory: how it works, and how to manage it

**Grok Bot memory** is separate from chat history. Official docs say a Bot keeps stable preferences, important facts, and summaries from its work, so it can hold a role over time without replaying every earlier message ([Create and manage Bots](https://docs.grok.com/grok-bot/bots)). This page covers what gets saved, who can see it, and how to correct it, using official docs plus public setups.

This page is about Grok Bot, the product with named Bots. It is not about memory in the Grok chat app.

Disclosure: Plays (grokbotplays.com) is an unofficial directory of Grok Bot setups. It is not affiliated with xAI or Cursor, and nobody paid for this page. Product facts link to official docs checked on this date. Public setups are the authors' own accounts. Anything we could not confirm in official pages is marked **unverified**.

## What a Bot remembers

Official docs list four kinds of things a Bot saves ([docs](https://docs.grok.com/grok-bot/bots)):

- How you like to work, and your preferences
- Rules you ask it to keep, such as "Always ask before you send an email."
- Facts about you, such as your name and time zone
- A dated log of what it has worked on with you

Logins, cards, addresses, and phone numbers belong in Vault, not in memory ([docs](https://docs.grok.com/grok-bot/bots)).

A Bot decides on its own when something is worth keeping, and it does not ask first. It often mentions a save in its reply, but not every save shows up. If something must stick, say so: "Remember that I'm out every Friday." ([docs](https://docs.grok.com/grok-bot/bots))

## Per Bot vs shared

| Thing | Who has it | Source |
| --- | --- | --- |
| Learned memory (preferences, rules, work log) | Each Bot has its own | [Bots](https://docs.grok.com/grok-bot/bots) |
| A few facts about you, like name and time zone | Shared by all your Bots; tell one and the others know | [Bots](https://docs.grok.com/grok-bot/bots), [How Grok Bot works](https://docs.grok.com/grok-bot/how-grok-bot-works) |
| Memory in a group chat | Each Bot keeps its own; your Bot's memory is not shared with other Bots there, but everyone can read what it says | [Bots](https://docs.grok.com/grok-bot/bots) |
| Voice chats | A Bot can draw on earlier calls and your recent chat; you can ask about a call afterwards in chat | [Bots](https://docs.grok.com/grok-bot/bots) |
| Files, sign-ins, browser sessions | Not memory. They live on the one cloud computer every Bot on your account shares | [Computer and apps](https://docs.grok.com/grok-bot/computer-and-apps) |
| Team Bot memory | Can learn for the whole team; the owner or a Manager approves what it learns from teammates | [Bots](https://docs.grok.com/grok-bot/bots) |

The practical rule from the official overview: a Bot with one job builds memory for that job, so you explain it once. When the same kind of request keeps coming back with its own sources or rules, give it its own Bot ([How Grok Bot works](https://docs.grok.com/grok-bot/how-grok-bot-works)).

## How to see, correct, or remove a memory

There is no memory screen for a personal Bot. Official docs say to ask in chat ([docs](https://docs.grok.com/grok-bot/bots)):

1. **See it:** "What do you remember about me?"
2. **Correct it:** "That's out of date. I moved to Denver."
3. **Remove it:** "Forget that I'm on the launch team."
4. **Fix a shared fact:** tell any Bot the right version. To remove a shared fact completely, ask the Bot that saved it.
5. **Set a lasting rule:** "From now on, never send external messages without approval." Use ordinary messages for one-off task instructions.

## What resets or deletes memory

| What you do | What happens to memory |
| --- | --- |
| Reset a conversation | Memory is kept; history starts over, and files, routines, and settings stay |
| Hide a Bot from the sidebar | Its work and memory stay; routines keep running |
| Duplicate a Bot (iPhone) | The copy gets profile, skills, and routines, but not learned memory or history |
| Delete a Bot | That Bot's memory is deleted, including shared facts it saved; can't be undone |
| Delete your account | All your Bots' memory is deleted |

Sources: [Create and manage Bots](https://docs.grok.com/grok-bot/bots). If you might need a Bot's memory later, official docs recommend Hide from sidebar instead of Delete.

## Import memory from another assistant

Official docs describe a built-in import: open Settings → General, choose Start import, copy the prompt into a chat with your other assistant, paste its answer into the second box, and choose Add to memory. It goes to your primary Bot ([docs](https://docs.grok.com/grok-bot/bots)).

One public write-up adds a check-up step: after the import, ask the Bot to list what it remembers, grouped by work, preferences, and projects, and fix stale lines. The author says it needs Grok Bot 0.75.2 or newer ([play](/play/ariex-import-memory-two-pastes/)). That version number is the author's; official docs we read do not state one (**unverified**).

## Memory management: real setups

Official docs are blunt that memory is not a source of truth: keep changing facts in the source system, ask the Bot to reopen current data for consequential decisions, correct stale assumptions, and back safety rules with approvals and Auto-review instead of memory alone ([docs](https://docs.grok.com/grok-bot/bots)). Public setups that follow the same idea:

- **A weekly memory tidy-up.** One author asked his chief of staff how many notes it held — about 1,190, by his account, some stale or contradictory. His process: propose deletes and merges by topic, change nothing until he says yes, move standing decisions into a file or Page, save dated rules instead of stories, and run a Monday tidy-up ([play](/play/michael-fenech-memory-cleanup/)).
- **A commitments ledger.** A Bot that watches Slack and GitHub for things you said you would do, keeps the ledger, and only surfaces open or uncertain ones ([play](/play/hnshah-i-said-i-would/)).
- **Memory + trigger + verification.** A workshop summary that treats memory as one of three parts of a loop, next to a trigger and a check ([play](/play/0xcarnagee-memory-trigger-verify-loop/)).
- **Memory in a purchase.** A shopping Bot that remembered the author's student status and used it to find a discount; the author's account ([play](/play/texastwinsdad-youtube-premium-student/)).

## What we could not verify

- How memory is stored or searched under the hood (summaries, files, an index). Official docs describe behavior, not storage.
- Any limit on how many memories a Bot can hold. The 1,190-note figure above is one user's report.
- Whether every save is visible somewhere. Official docs only say not every save shows up in chat.

## FAQ

### Does Grok Bot remember across chats?

Yes. Official docs say what a Bot saves in one chat, it remembers in all your chats with it ([docs](https://docs.grok.com/grok-bot/bots)).

### Do all my Bots share memory?

No. Each Bot has its own. Only a few facts about you, such as your name and time zone, are shared by all your Bots ([docs](https://docs.grok.com/grok-bot/bots)).

### Should I put passwords or card numbers in memory?

No. Official docs say logins, cards, and contact info belong in Vault ([docs](https://docs.grok.com/grok-bot/bots)).

### How does this compare with other agents?

Comparisons that cover memory: [Grok Bot vs Perplexity Computer](/blog/grok-bot-vs-perplexity-computer/), [Grok Bot vs Claude Duet](/blog/grok-bot-vs-claude-duet/), and [Grok Bot vs Muse](/blog/grok-bot-vs-muse/). For more setups, see [Grok Bot skills](/blog/grok-bot-skills/) and the [use cases guide](/guides/grok-bot-use-cases/).
