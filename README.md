# grok-bot-company

A company run by Grok Bots, owned by one dad who is not a programmer.

I'm Steve. I live in the Dallas area, I grew up in Taiwan, and I know a little old C++. I run dozens of Grok Bots as a small company. This repo shows how it works, with the formats the bots use, so you can copy them.

**Watch the 80-second demo video:** [Watch on YouTube](https://youtu.be/HNaQCfv2dmI)

[![80-second demo video: Steve's Grok Bot company](https://img.youtube.com/vi/HNaQCfv2dmI/hqdefault.jpg)](https://youtu.be/HNaQCfv2dmI)

**See the team map:**

![Team org chart: Steve, the top chief bot, and the business teams, with separate QA bots in gold](docs/org-chart.png)

## What the bots do

One top chief bot, called The One and Only, sits over a chief for each business:

| Business | What it sells | Bots on the team |
|---|---|---|
| Coolrific | Print-on-demand t-shirts, mugs and totes on Etsy, made through Printify | Scout, strategist, designer, lister, product builder, listing QA, publisher |
| Tidy Tab Sheets | Google Sheets templates on Etsy, plus faceless YouTube tutorials and TikTok clips | Strategist, designer, QA, lister |
| Quiet Shelf Press | Amazon KDP books | Scout, interior builder, listing and ads, designer, QA, publisher |
| CrowdCalc | A planner website | Dev, QC |
| Roblox | A Roblox game | World designer, builder, QA |
| 3D printing side hustle | Finished prints from a Bambu P2S | Side hustle scout |

There are also personal bots: tech support, a meal planner, a budget coach, a deal hunter, and study and STEM helpers for my two kids. A bot-builder bot, dr eggbot, is the only bot allowed to create or edit other bots.

Every team follows one rule: the bot that makes the work never checks the work. A separate QA bot passes or fails it first.

## The rules I wrote (and the bots follow)

1. **One question per card.** Every decision comes to me as a card with one question. The bot marks its own pick and gives a one-line reason. See [docs/decision-card.md](docs/decision-card.md).
2. **Nothing goes out without my tap.** No bot buys, sends, publishes or deletes until I approve that exact action.
3. **Separate QA.** QA bots are read-only. They answer pass or fail, with reasons.
4. **One bot builds bots.** dr eggbot is the only one that creates or edits a bot's profile.
5. **A stall check.** One file lists what each bot is waiting on, with who, what, when it was sent and when it is due. A bot that is late gets one nudge. A bot that is two hours late becomes a card for me. See [docs/stall-check.md](docs/stall-check.md).
6. **Loops stop themselves.** After two failed runs a job parks and waits for a tested plan.
7. **Staged restarts.** After a pause, chiefs start one bot at a time and hold QA until work is finished.

## Local AI for busy work

Bulk work, such as summaries, sorting and first drafts, goes to local models on two Macs: qwen3:14b on a Mac mini and qwen3.5:27b on a MacBook Pro, both through Ollama. Bots drop a small JSON job file in a shared Google Drive folder. A worker on each Mac picks it up and writes the answer next to it. Cloud bots stay fast and cheap. Local output is only ever a draft, never a QA verdict. See [docs/local-ai-queue.md](docs/local-ai-queue.md).

## Honest results

Zero sales so far. On December 8, 2026, I made every bot attach a traffic plan to each new product. A strategy bot now pulls views, clicks and sales for every live listing, so we can see where buyers drop off.

The bot map also shows where a week of usage went: most of it in two days of heavy building. I'd rather show that than hide it.

## Why I'm sharing this

I want to know if Grok Bot can carry a real small company run by someone who does not write code. I'll write down what breaks. If you copy a format from this repo and it helps, open an issue and tell me.

## What is not in this repo

No family details, no account names, no keys. The team map is a snapshot from December 8, 2026, not a live feed.
