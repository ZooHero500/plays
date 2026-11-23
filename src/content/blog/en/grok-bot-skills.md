---
title: "Grok Bot skills: how to save, teach, and reuse a workflow (checked Nov 23, 2026)"
description: "Grok Bot skills from official docs: save a reliable task, teach a browser workflow, share private or team skills, then turn one into a routine. Includes real setups from Plays."
slug: "grok-bot-skills"
date: 2026-11-23
---

# Grok Bot skills: save a workflow, then reuse it

A Grok Bot skill is a reusable set of instructions for how to do a task: the steps, decision rules, expected output, and safety boundaries. A routine is different. It tells one Bot *when* to run a workflow, on a schedule or when something happens. Official docs say to start with a one-time task, make it reliable, save the method as a skill, and only then automate it ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

_Last checked 2026-11-23._

> **Every play links to its source.** Most plays link to the X post they came from; others link to GitHub, LinkedIn, YouTube, x.ai, a blog, or similar. Open the source to check the original before you copy a setup.

Plays is an unofficial directory of Grok Bot setups, not affiliated with xAI or Cursor. The product facts below come from the linked official pages on this date. Anything we could not confirm there, including usage numbers and unofficial limits, is marked **unverified**.

## What a useful skill contains

Official docs say a useful skill states ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)):

1. When to use it
2. Required inputs and access
3. The sequence of work
4. How to validate the result
5. What to return
6. What requires approval

Skills are available across your Bots, although a Bot may need the relevant app or login to use one. To use a skill, ask the Bot for it by name. Use `@` for Bots, groups, routines, and apps ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

## Save a skill from a task that already worked

After a Bot has completed a task the way you want, ask it to save the process. Official docs give this example ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)):

> Save the process we just used as a skill called “Weekly account health.” Include the source systems, risk definitions, output format, and the rule that customer contact always requires approval.

That order matters: the official guide is to run the work once, then save it, then schedule it. The official play on Plays follows the same sequence ([play](/play/official-teach-routine/)).

## Teach a workflow by demonstration

When **Teach a task** is available, you can demonstrate a browser workflow instead of describing every step ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)):

1. Open a one-to-one Bot conversation and its computer view.
2. Choose Teach a task.
3. Describe the result you are about to demonstrate.
4. Perform the workflow once.
5. Stop the recording and review the skill the Bot creates.
6. Test it on a safe example before scheduling it.

Teaching records visible computer interaction for up to ten minutes. It does not record microphone audio. Official docs say to avoid exposing secrets during the demonstration and to use the secure handoff flow for credentials. The learned skill is a draft: add decision rules, failure handling, and approval boundaries that may not be obvious from one example. Teach-by-demonstration may be enabled gradually. If the control is not visible, ask the Bot to create a skill from written instructions and the completed task ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

Setups people have shared, each linked to the original post:

- Screen-share how you research and reply to a high-value lead, save that as a skill, and have a morning pass draft only the ones worth sending. You still send ([play](/play/karanc12-lead-teach-skill/)).
- Record yourself doing a repeatable web task, turn the recording into a skill, and rerun the same task. The author reported 1,316,200 tokens with plain instructions versus 782,200 with the taught skill on one stock-and-delivery check. That comparison is the author's, from one experiment, and is **unverified** here ([play](/play/michael-fenech-teach-skill-cut-tokens-40/)).

## Packaged skills, private skills, and team sharing

Use **Connect apps** in the sidebar to discover and install supported apps and packaged skills ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations), [computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)).

Private skills are one library shared by all your Bots. If a Bot can't find a private skill, official docs say to open Connect apps, select the connected count next to the title, and enable it for the current Bot under Private skills ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

If you are on a team, you can publish a private skill so teammates can use it. On desktop, open the skill from Connect apps and choose **Publish** in its header. A skill needs a description before you can publish it. After you publish, you can **Sync** later edits to the team's copy, copy a link, or unpublish. Publishing can be refused if you are not on a team, or if a team admin has turned off member publishing. Skills that came with an app or with a Bot's template can't be published. You can also ask a Bot to save a skill just for itself; if you later share that Bot, the skill is shared with it ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

## After the skill is solid, make it a routine

Ask the Bot that should own the recurring job to run the skill on a schedule or when an event happens, and confirm the owning Bot, time zone, inputs, expected result, approval boundary, and what to do when a source is missing. A new routine waits for its next scheduled time; it does not run when it is created. Use **Test** when the routine offers it, and treat a test as real work ([skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)).

For the schedule, triggers, and fixes when a run does nothing, see [Grok Bot routines](/blog/grok-bot-routines/) and [Grok Bot routines not working](/blog/grok-bot-routines-not-working/).

## Other real setups on Plays

These are author-shared workflows, not official tutorials:

- A prompt that looks through recent requests, ranks repeats, and saves the top five as one-word skills, tested as drafts ([play](/play/mahaximus-skill-builder-prompt/)).
- An `/optimize` skill that measures speed first, applies safe fixes on a separate branch, reruns the same tests, and reports what it could and could not measure ([play](/play/sebbsssss-optimize-skill/)).
- A five-point skill audit: when to use the skill, prerequisites, self-checks, failure handling, and whether it is safe to run twice ([play](/play/grokbotradar-skill-check-prompt/)).
- Ask a Bot to run the usage-review skill and answer from the actual usage report. The author posted skill text from his own Bot; whether that exact skill is built in for every account is **unverified** ([play](/play/tpgoebel-usage-review-skill/)).

If a Bot also needs a connected app to run the skill, see [Grok Bot connectors](/blog/grok-bot-connectors/). New to the product? Start with [how to use Grok Bot](/guides/how-to-use-grok-bot/).

## What we could not verify

- An official cap on how many skills you can save. One author reported that only the first 100 self-saved skills, counted A to Z by name, appeared to load, and went from 232 self-saved skills down to 97. That limit is not in the official skills docs we checked on this date, so it is **unverified** ([play](/play/cradrrat-skills-100-az-limit/)).
- Token or usage savings from teaching a skill, including the 40.6% figure above. Official pricing pages do not publish a cost per skill run ([Grok Bot pricing](/blog/grok-bot-pricing/)).
- A complete catalog of packaged marketplace skills. Official docs point you to Connect apps to browse what is currently offered; we did not copy a third-party list.
