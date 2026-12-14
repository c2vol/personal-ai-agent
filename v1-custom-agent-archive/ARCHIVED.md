# Archived: v1 custom agent (2026-10-31)

This is my first version of the personal AI agent: a Python folder task queue (`agent.py`) that
sends each task to the Anthropic API and saves a draft. It has dry-run mode and unit tests.

**Why it's archived (2026-11-10):** building texting, memory, scheduling and security myself
wasn't going to hold up long-term. I switched to Hermes Agent, which already does those things,
so I can spend my time using the agent instead of building it.

Everything here still works as it did. See `README.md` in this folder for how to run it, and
`Notes/` for the original planning. The Anthropic API account checklist in
`Notes/2026-10-31-api-account-setup.md` still applies if I use Claude as Hermes's model.
