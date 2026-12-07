# Team Rules

These rules apply to every teammate's AI agent.

- Read spec.md before making any change. If spec.md does not exist yet, say so and continue.
- After each request, add an entry to your own log, `prompt-logs/<name>.md`, where `<name>` is `git config user.name` in lowercase with hyphens (for example `prompt-logs/jane-smith.md`). Each entry has the date and time, the prompt word for word, a summary of what was done and whether it worked, and the files changed. Never reconstruct a prompt or time you do not have. `prompts.md` is the earlier shared log; keep it, but do not add to it.
- Pull before starting work, and push after every change that passes validation.
- Units are US customary; label every number shown to the user.
- Rerun the validation cases in spec.md after every change.
- This repository is public. Never commit passwords, API keys, or private information.
- If there is a merge conflict, explain what each version does and recommend how to combine them. Do not change anything until the user approves.
