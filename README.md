# Personal AI Agent (Hermes Agent on my Mac mini)

An always-on AI agent on my Mac mini. I text it tasks from my phone over Telegram, and it runs
scheduled jobs while I'm away. It's built on [Hermes Agent](https://github.com/NousResearch/hermes-agent)
(Nous Research, MIT license), not custom code. The goal is to get real work done efficiently,
not to build a resume project.

## Status
- 2026-10-31: Built v1 of a custom Python agent (folder task queue). Archived in `v1-custom-agent-archive/`.
- 2026-11-10: Switched to Hermes Agent. Cloned the source to `~/Projects/hermes-agent-source` to read
  (outside this repo, nothing run). Picked OpenRouter ($10 prepaid, auto top-up off) for the model.
- Next: finish step 1 (OpenRouter account), then step 2 (`hermes` macOS user). Hermes is not installed yet.

## Setup plan (in order)
- [ ] 1. Model account with a spending cap (OpenRouter prepaid, or the Anthropic API)
- [ ] 2. Separate standard macOS user `hermes`
- [ ] 3. Check Docker/Colima
- [ ] 4. Install Hermes as the `hermes` user, run `hermes setup` with the Docker backend, then `hermes doctor`
- [ ] 5. Telegram gateway with an allowlist (only me), `hermes gateway install`, Mac set to never sleep
- [ ] 6. First scheduled job: a 7 a.m. text with my WGU tasks for the day
- [ ] 7. Weekly maintenance: `hermes update`, review skills and memory

## Security rules
- Hermes runs under a separate standard macOS user with no access to my personal files
- Docker terminal backend, so commands run in a sandbox
- Telegram allowlist set to my account only; no ports exposed to the internet
- Keys live only in `~/.hermes/.env` (set with `hermes config set`), never in this repo or a chat
- Stay on the latest version (`hermes update`); Hermes had several security fixes in 2026
- No email, inbox or financial access until the basics are locked down
- Watch for prompt injection in anything the agent reads (web pages, files, messages)
- Check my spending cap every time I add a scheduled job or loop

## Folder layout
- `Notes/`: dated notes on decisions, what broke, and what I learned
- `claude-project-instructions.md`: the custom instructions for my Claude Project
- `v1-custom-agent-archive/`: the original custom Python agent and its notes (reference only)
- `.gitignore`: keeps secrets and caches out of Git

## Reference docs
- Hermes guide: https://claude.ai/artifact/BeFHGBv8ByDMzUhYLnLMeH
- Setup plan: https://claude.ai/artifact/Gi9tdgmwkE2vSBYhbPLEYM
- Hermes docs: https://hermes-agent.nousresearch.com/docs
