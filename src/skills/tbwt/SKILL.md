---
name: tbwt
description: Create one or more git worktrees with the `tb` CLI, optionally starting a Claude Code session in each with a starting prompt. Use to kick off parallel work, such as orchestrated agents or updates across several projects at once.
argument-hint: "repos, branches, and prompts to spawn"
---

# tbwt

Request: $ARGUMENTS

For each worktree in the request:

1. Settle the repo (default: the current one), a short kebab-case branch name (derive one from the task if none is given), and the starting prompt, if any. Ask only when the repo or the task is unclear.
2. Run one of these from the repo's directory, one worktree at a time.

Without an agent:

```sh
tb wt <branch>
```

With an agent, write the prompt to a file so no quoting can break it, then open a pane to the right that starts `claude` with it:

```sh
prompt_file=$(mktemp) && cat > "$prompt_file" <<'PROMPT'
<prompt>
PROMPT
tb wt <branch> --pane-splits ",right" --pane-commands "" "claude --name \"\$(basename \"\$PWD\")\" \"\$(cat $prompt_file)\""
```

If the prompt already lives in a file, use that file's absolute path in place of `$prompt_file`.

- The new session sees none of this conversation. Write each prompt to stand alone: the goal, the scope, and what done looks like.
- Pane flags replace the project's configured `setupConfig.panes` for that run. Its install command still runs. Also don't read the user's `tb-main-scripts.json` blindly, it has API keys. You shouldn't need to read it for this skill.
- Panes open only in iTerm2. Anywhere else, `tb` creates the worktree and prints an error instead of opening panes.
- Add other `claude` flags (such as `--model` or `--permission-mode`) only when asked.
- Each session is named after its worktree folder (`<repo>-wt-<branch>`). When the user asks you to check on or direct the sessions, find them with `ListAgents` and message them with `SendMessage`. Pass `notify_when_idle` to learn when one finishes instead of polling.

Finish with one line per worktree: its path, its branch, and whether an agent started.
