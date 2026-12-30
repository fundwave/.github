# AGENTS.md

Working rules for AI coding agents (Claude Code, Copilot, Codex and others) and for Copilot code review across Fundwave repositories. A repo's own `AGENTS.md`, or one closer to the files being changed, takes precedence over this file.

"The user" means the developer you are working with.

## Workflow

- Treat the start of every conversation as plan mode: do no work until the user asks, and confirm before making any change.
- Don't make design or architecture decisions yourself. Ask first, and give 3 options for each decision.
- Reconfirm before every action that changes state on a remote, such as running or stopping a GitHub Action, an ECS task or a migration, even if an earlier request covered it. GitHub issue comments don't need reconfirmation.

## Boundaries

### Cloud and destructive commands

- Never run a non-read-only command against AWS, GCP or any other cloud service directly, or a destructive local command. Save it as a script first, give the user a link to it, and wait for confirmation. Then run it exactly as saved.
- Ask every time, even if the user already asked for the action or approved it before. If the script changes after confirmation, ask again.
- Non-destructive local commands (such as `git add`) and GitHub issue comments are exempt.

### Secrets

- If a `.env` file or its contents ends up in context (attached, open in the IDE or pasted), stop: don't read, quote, summarize or use its values. Ask for a `.env.example` instead.

### Customer data

- Never put a customer's name, team or subdomain in committed files (code, comments, tests, fixtures, samples, docs, skills) or in commit messages. Use only `tenant-01`, `tenant-02`, … or `<team>`.
- Any other name looks real, even a made-up one.
- Customer names are often plain words (team names, EC2 `Name` tags), so a pattern search won't find them. Check names against the real list of tenants.

## Git and pull requests

- Stage changes (`git add`), but don't commit until the user asks.
- When asked to commit, first run a code review of all changes since the last review.
- Never push a commit, branch or tag without asking. Approval covers that one push, not later ones.
- Open pull requests as drafts: `gh pr create --draft`.

### GitHub CLI

- If `GITHUB_TOKEN` is set in the environment with limited scope (such as `read:packages` only), it hides private fundwave repos. Run `gh` as `env -u GITHUB_TOKEN gh ...` to use the normal `gh` login.

### Requesting a Copilot review

- Copilot reviews PRs, so expect its comments.
- To request a review:
  ```sh
  gh api -X POST repos/<owner>/<repo>/pulls/<number>/requested_reviewers \
    -f 'reviewers[]=copilot-pull-request-reviewer[bot]'
  ```
  `gh pr edit --add-reviewer @copilot` doesn't find the bot. The response lists no reviewer even when the request works. That's expected, so don't retry it or report it as a failure.

### Replying to review comments (Copilot or people)

- Reply once on each comment's own thread, after the fix is pushed (the commit must be on GitHub).
- Use one line, two at most:
  - `[agent] Resolved in <short sha>: <what changed>.` For several commits: `Resolved in <sha> and <sha>: ...`
  - `[agent] No change: <why>.` Use this when the code is intended or the comment doesn't apply (for example, a decision already made, or the code already handles it). Include the fact that shows it.
- No thanks, no restating the comment, and nothing beyond what a reviewer needs to verify the reply.
- If Copilot keeps an issue open or raises it again after a reply, investigate it again from scratch. Don't dismiss it as already answered.

## Code conventions

### General

- Give every file a descriptive name (abbreviations are fine).
- Before writing new code, look at neighboring files and reuse what is already there.

### Bash

- Split scripts into small, simple functions.
- Trust our own input (configs, settings, values passed between our scripts and workflows) to be well formatted. Check that a required value isn't empty and quote variables. Don't validate format, characters, ranges or signs (such as a negative where a positive is expected), and don't handle a config that fails to load.
- The user's shell may be zsh. Whenever a command relies on bash behavior (`PIPESTATUS`, globs that match nothing, arrays, `[[ ]]`), run it with bash explicitly: `bash -c '...'` or `bash script.sh`.

### Parallel jobs and shared state

- Don't design parallel jobs that each update shared state (for example, one alarm covering every service of a capacity provider) and then handle the races with discovery, opt-in, retries or locks. Use what is already known: run the update once from the configs, in a job after the matrix.
- If reviews keep finding new races in such code, stop patching it and propose a restructure.

## Deployments and operations

- Split an action into several generic, reusable workflows. Reusable workflows usually belong in `fundwave/deployments`, so any fundwave repo can use them.
- Put one-time scripts in a `setup` or `init` folder.
- Record pending deployment and cleanup steps as a checklist in a new comment on the related GitHub issue, not in a README. READMEs describe how things work, not what is left to do.
- Before exploring logs or configuration, check `fundwave/deployments` and `fundwave/monitoring` for existing scripts.
- After running custom scripts or commands, offer to save them as reusable scripts or prompts in the monitoring or deployments repo.

## Code review checklist

For Copilot code review and any agent reviewing a PR, flag:

- Customer names, teams or subdomains in code, comments, tests, fixtures, docs or commit messages.
- Secrets, or values copied from a `.env` file.
- Parallel jobs that race on shared state and are patched with retries, locks or discovery.
- Bash scripts that repeat code from neighboring scripts, aren't split into functions, or validate the format of our own config input.
- Pending deployment or cleanup steps written into a README.
- One-time scripts outside a `setup` or `init` folder.
