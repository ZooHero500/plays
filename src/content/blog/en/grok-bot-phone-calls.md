---
title: "Grok Bot phone calls: how they work, limits, and real setups (checked Nov 30, 2026)"
description: "Grok Bot phone calls from official docs: US-only calls from the desktop and phone apps, approval before each call, live transcripts, and recordings. Includes real Plays setups and the calling terms."
slug: "grok-bot-phone-calls"
date: 2026-11-30
---

# Grok Bot phone calls: how they work, and what official docs actually say

**Grok Bot phone calls** are a documented feature, not a rumor. Official docs say a Bot can call a business for you — for example to book a table or ask about an order — then tell you how it went. Calls are available in the US only, from the Grok Bot desktop and phone apps ([Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)).

This page is about outbound and inbound phone calls a Bot places or receives for you. That is different from a voice chat with the Bot itself, which is a live spoken conversation *with* your Bot in the app ([same docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).

Disclosure: Plays (grokbotplays.com) is an unofficial directory of Grok Bot setups. It is not affiliated with xAI or Cursor, and nobody paid for this page. Feature and policy facts below link to official docs or terms. Public setups are the authors' own accounts; we did not sit on those calls. Anything we could not confirm in official pages is marked **unverified**.

## How to place a call

Official docs describe this sequence ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)):

1. Ask the Bot to call, in the desktop app or the phone app.
2. The first time, agree to the calling terms, or decline. The docs say those terms include that you will only call US businesses and people who have consented to hear from you.
3. Before each call, review who the Bot will call, then choose **Call** or **Cancel**.
4. While the call runs, the card shows status and a live transcript. You can **End call**. When **Take over** shows, you can join the call yourself; the card says Connecting you…, then Transferred to you.
5. If the other side asks something the Bot can't answer, a card shows the question and how long you have to respond. You can type an answer and send it, or skip.
6. If the Bot wants to give the call more details while it's live, it asks you first.
7. When the call ends, the card shows the length. You can reopen it to read the transcript and play the recording. On desktop, Call actions also include copy transcript, export transcript, and download recording.

Official docs also say phone calls a Bot makes are not used to train SpaceXSI's models, whatever your privacy settings ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).

A short brief helps before you start. One public write-up recommends three lines: the outcome you want, your walk-away number, and what the Bot must check with you before it agrees to anything ([play](/play/grokbotskool-three-line-call-brief/)). Another author created a new Bot for calling after existing Bots could not place a call, and tested by calling himself first. Whether every older Bot can call is **unverified** in official docs; treat that as one user's report ([play](/play/rydawg42-call-bot-test/)).

## Limits and rules from official terms

The [Grok Bot Terms](https://x.ai/legal/grok-bot-terms), section 2.7, add policy on top of the how-to. As of this check, they say:

- Grok Bot may place or receive calls on your behalf. You are the caller of record and are solely responsible for compliance, including telemarketing, robocall, caller ID, and call-recording laws such as the TCPA.
- You may only call people who have agreed to hear from you, and you must obtain required consents.
- You may not use calls for marketing or mass calls, fraud, harassment, impersonation, emergency services, or other prohibited purposes.
- Calls identify themselves as made by a virtual assistant on your behalf and may be recorded. You may not alter or disable those disclosures.
- Calls are not a telephone service and cannot be used to reach emergency services.
- The provider may assign temporary numbers, honor opt-outs, block numbers or regions, limit or end calls, and suspend access.

This is not legal advice. If you are unsure whether a call is allowed, do not place it.

## What people have used it for

These are public Plays, not a performance record:

- A plain-language request to order pizza from a usual shop, including lookup, a coupon, and the phone call. The coupon and completed order are the author's account ([play](/play/john-bikis-pizza-phone-order/)).
- A doctor's appointment booked while the author was driving ([play](/play/minchoi-doctor-appointment-call-driving/)).
- Moving a Friday dinner booking from 7pm to 8pm without picking up the phone ([play](/play/scrypt22-call-restaurant-move-booking/)).
- A call to a resort ([play](/play/texas-twins-dad-resort-call-phone-menu/)).
- A first test call to the author's dad ([play](/play/erinnfl-test-call-dad/)).

One author also described asking Grok Bot to transfer a live voice call to a different Bot. The play itself flags this as a workaround, not a documented official feature, so it is **unverified** here ([play](/play/texas-twins-dad-voice-call-transfer/)).

Savings claims are also the author's, not something we audited. One post says a Bot helped cut a phone bill by $120 a year; that figure is **unverified** ([play](/play/texastwinsdad-phone-plan-120-saved/)).

## What this is not

- **Not a voice chat with your Bot.** Voice chat is a spoken conversation in the Grok Bot app. A phone call goes out to a business or person. Official docs cover both, in separate sections ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).
- **Not a custom phone-tree stack you host yourself.** Some public write-ups wire Twilio or the Grok API into their own call flow. That is a different architecture than the built-in call button in the Grok Bot app. This page does not treat those as the official feature.
- **Not available worldwide, as of this check.** Official docs say US only.

## What we could not verify

- State-by-state availability inside the US, including any extra blocks beyond the terms' "block numbers or regions" language. Third-party articles mention individual states; official docs we fetched on this date do not name them, so those claims stay **unverified**.
- Whether a Bot can reliably navigate every phone menu or hold queue. Official docs do not describe that step by step.
- Call quality, typical duration, or cost per call. Official pricing pages we re-checked list plan prices, not a per-call rate ([pricing](https://x.ai/pricing)).
- Whether every existing Bot can place a call without being recreated. That appears only in a user report, above.

## FAQ

### Can Grok Bot make phone calls?

Yes, according to official docs: in the US, from the desktop and phone apps, after you accept the calling terms and approve each call ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).

### Can I listen in or take over?

Yes. The call card has a live transcript. When Take over is available, you can join the call yourself ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).

### Are the calls recorded?

Official terms say calls may be recorded, must identify themselves as a virtual assistant, and you may not disable those disclosures ([terms](https://x.ai/legal/grok-bot-terms)). Official docs also say you can play and download the recording after the call ([docs](https://docs.x.ai/grok-bot/chat-and-collaboration)).

### Can I use this for sales outreach or marketing calls?

Official terms say you may not use calls for marketing or mass calls ([terms](https://x.ai/legal/grok-bot-terms)). Do not treat a product feature as permission.

### Where can I see more setups?

Browse the [Plays catalog](/), or start with [how to use Grok Bot](/guides/how-to-use-grok-bot/). If you are comparing agents, [Grok Bot vs Claude Duet](/blog/grok-bot-vs-claude-duet/) notes that official Claude Duet help says Duet does not make phone calls.
