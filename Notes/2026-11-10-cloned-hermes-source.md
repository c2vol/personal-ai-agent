# Cloned the Hermes source to read (2026-11-10)

## What I did
- Cloned the Hermes repo to `~/Projects/hermes-agent-source` with
  `git clone --depth 1 https://github.com/NousResearch/hermes-agent.git hermes-agent-source`.
- Kept it outside `personal-ai-agent/` so I don't nest one git repo inside another.
- Did NOT run the installer or anything in that folder. Installing happens in step 4, as the
  `hermes` macOS user, so it can't touch my main account's files.

## Decisions
- "Downloading" and "installing" are different things. Cloning is just files; installing runs code.
- Model account: going with OpenRouter, $10 prepaid, auto top-up off. I'll create the API key in
  step 4 so it goes straight into `~/.hermes/.env` and never sits anywhere else.

## What broke and how I fixed it
- I typed `git clone --depth 1` and hit Enter without the URL. Git said
  `fatal: You must specify a repository to clone.` and printed its help. Nothing was broken;
  I re-ran it with the URL and folder name.

## What I learned
Read the first line of an error and the `usage:` line: `[ ]` means optional and `< >` means
fill this in. Also, Hermes is huge (11k+ Python files), so I read it with one question at a time,
starting with the per-folder `AGENTS.md` files.
