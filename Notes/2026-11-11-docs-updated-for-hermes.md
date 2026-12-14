# Updated the project docs for the Hermes switch (2026-11-11)

## What I did
- Rewrote `README.md` so it describes the Hermes setup, not the old custom agent. The setup plan
  in the README now uses the same 7 steps as my Claude Project instructions, so there's one plan
  instead of two that drift apart.
- Added the missing security rules to the README: prompt injection, no financial access, and
  checking my spending cap whenever I add a scheduled job.
- Added links to the Hermes guide, the setup plan, and the official Hermes docs.
- Relabeled the `queue/`, `output/` and `logs/` lines in `.gitignore` as v1 leftovers. I kept them
  in case I ever run the old agent again.
- Left my older notes alone. They're a record of what I thought at the time, even the parts that
  are out of date now (like "leaning toward option C").

## Decisions
- The old agent, its tests and its 10/31 notes were moved into `v1-custom-agent-archive/`, not
  deleted. Git shows that as "deleted" plus a new folder until I commit, and then it sees them
  as renames.

## What I learned
Docs go stale the moment the plan changes. Keeping the plan in one shape (the same 7 steps
everywhere) makes it obvious when something is out of date. Also, old notes are history: I add
new notes instead of editing old ones.
