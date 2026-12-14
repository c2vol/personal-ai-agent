# Hermes Agent Research and Next-Phase Plan (2026-11-10)

*Rough draft for planning. Nothing is installed yet. Full research is in the Claude doc "Hermes Agent: Full Guide & How It Could Help Evan" (https://claude.ai/artifact/BeFHGBv8ByDMzUhYLnLMeH). The phase-by-phase checklist is in "Personal AI Agent Project - Notes and Setup Plan" (https://claude.ai/artifact/Gi9tdgmwkE2vSBYhbPLEYM).*

## How this started
I saw Hermes Agent online. It's an open-source (MIT) agent from Nous Research, released
Feb 2026. The current version is v0.22.6 (Nov 2, 2026). It runs on your own machine, remembers
things across sessions, saves "skills" it learns, takes messages from Telegram, iMessage and other
apps, and runs scheduled (cron) jobs. That's basically the finished version of what my agent.py is
working toward.

## The big decision: build my own, switch to Hermes, or both?
| Option | Good | Bad |
|---|---|---|
| A. Keep building agent.py only | I understand every line; best for learning | Months to reach texting, memory, scheduling |
| B. Switch fully to Hermes | Texting and cron work this weekend | I learn configuring, not building; big security surface |
| C. Both (leaning this way) | Keep agent.py as my "built it myself" project; run Hermes as a time-boxed experiment and borrow its ideas | More to maintain |

**Decided: B (switch to Hermes).** My reason: the build-it-myself approach wasn't going to work
long-term, and what I want is an agent that gets real work done efficiently, not a resume
project. The v1 custom agent is archived in `v1-custom-agent-archive/` so it isn't lost.

## Hermes evaluation plan (one weekend)
1. **Prep:** make a separate standard macOS user `hermes`. Check whether Docker or Colima is
   already set up (I see a `.colima` folder in my home directory).
2. **Model:** use a budget model via OpenRouter with $10 prepaid, or my Anthropic API key once
   that checklist is done. Spend limit set first.
3. **Install** as the `hermes` user, then run `hermes setup` and pick the **Docker** terminal
   backend. Check it with `hermes doctor`.
4. **Telegram:** create a bot with @BotFather, run `hermes gateway setup`, and **turn on the
   allowlist** with only my account. Then `hermes gateway install` so it's always on.
5. **One cron job:** a 7 a.m. text with my WGU tasks for the day.
6. **Score it after one week:** usefulness, cost, how much babysitting it needed, and what I learned.

## Security rules (non-negotiable)
- Hermes had several CVEs in 2026, including remote code execution. Always run the latest version.
- Docker sandbox, a separate macOS user, an allowlisted gateway, no exposed ports.
- Keys only in `~/.hermes/.env` (set with `hermes config set`), never in this repo or a chat.
- Prompt injection is real: a web page or file can carry hidden instructions. No email or inbox
  access until the basics are locked down.

## Ideas to borrow for agent.py, even if I don't keep Hermes
- A Telegram bot as the "text it from my phone" input (answers my open question from 10/31)
- Scheduled jobs (macOS launchd or a simple schedule file)
- A "skills" folder: saved instructions for tasks I repeat
- A memory file the agent reads at the start of each task

## Voice (ElevenLabs), later
Hermes can send voice replies. The free Edge TTS works fine for just me, and ElevenLabs is the
premium option (free tier about 10k credits a month, paid from about $5-6). Text first, voice later.

## Still unchecked from 10/31
- Anthropic Console checklist steps 1-6 (credits, spend limit, API key in `.env`)

## Open questions
- [x] Option A, B, or C? **B: Hermes** (2026-11-10)
- [ ] OpenRouter budget model, or Anthropic API?
- [ ] Telegram now, iMessage later?
- [ ] Monthly spend cap during my job break?

## What I learned this session
"Self-improving" agents don't get smarter models. They build up saved notes and skills.
The hard part of an always-on agent isn't installing it, it's securing and maintaining it.
