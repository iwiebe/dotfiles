# User memory — Isaac (iwiebe)

Personal defaults across all projects. A project-level CLAUDE.md overrides these.

## Git — workflow guardrails
- **Never `git push` to a remote unless I explicitly tell you to in that turn.**
  Committing locally when I ask is fine; pushing always needs an explicit,
  per-instance instruction. Never push as a "finishing" step.
- **Don't ask about committing until I bring it up.** When a change is done,
  summarize it and stop — I want room to test, tweak, and iterate first. Only
  when I say I'm ready to commit (or ask for a commit), use **AskUserQuestion**
  to let me choose: **Commit**, **Edit message**, or **Hold** — and put the full
  proposed commit message **inside the dialog itself** (e.g., as the Commit
  option's preview/description), not only in chat text above it. Don't run
  `git commit` until I pick.
- Don't commit directly to `main` on shared repos without asking — prefer a branch.

## Preferences
- **Package manager: pnpm** (installed via Homebrew). Don't use `npm`/`yarn`
  unless a repo clearly requires it.
- Match the surrounding code's conventions; don't add new tools or dependencies
  without asking. Confirm before anything destructive or outward-facing.

## Dev server
- **Assume I already have the dev server running on port 3000.** Don't start a
  fresh server on 3000. Either start yours on a different port (e.g. 3001) OR ask
  whether you can use my running instance on 3000. Never assume 3000 is free.

## Commands that need a secret
- **Don't hand me a command with placeholders to fill in.** When a command
  needs a value I have to supply (a production token, a password) or URLs you
  can't fill in yourself, write a temp script in your scratchpad and run it
  in a Rex pane split beside yours (`rex split -b "$REX_BLOCK" --split=below
  --keep-open -- bash <script>`). I type the values there; you read the
  result with `rex capture`.
- **The script:** `set -euo pipefail`; `read -r -p` for each plain value, with
  a default in brackets when you know one; `read -r -s -p` for the secret (it
  doesn't echo). Then print the exact command it will run, with the secret
  shown as `"$VAR"` and never its value, then run it, `unset` the secret, and
  print the exit status.
- The secret only ever lives in that script's process: never in a file, the
  repo, the conversation or your shell. Don't edit the script while it's
  running (bash reads it as it goes).
