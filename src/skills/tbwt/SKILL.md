---
name: tbwt
description: Create one or more git worktrees with the `tb` CLI, optionally starting a Claude Code session in each with a starting prompt. Use to kick off parallel work, such as orchestrated agents or updates across several projects at once.
argument-hint: "repos, branches, and prompts to spawn"
---

# tbwt

Request: $ARGUMENTS

For each worktree in the request:

1. Settle the repo (default: the current one), a short kebab-case branch name (derive one from the task if none is given), and the starting prompt, if any. Ask only when the repo or the task is unclear.
2. Run `tb wt -p` from the repo's directory, once per repo. It lists the setup profiles, with the position and command of each pane, and creates nothing. Pick a profile for each branch:
   - The user named or described one: use the match. If nothing matches, show the available profiles and ask.
   - Otherwise, use a profile whose name or pane commands clearly suit that branch's task. If none stands out, use the default.
3. Run one of these from the repo's directory, one worktree at a time.

Without an agent (leave out `-p` when the default was picked only because none stood out, so the project's own setup settings apply):

```sh
tb wt <branch> -p <profile>
```

With an agent, write the prompt to a file so no quoting can break it, then pass the profile's panes as flags, with one of them starting `claude`. This is the command for a repo with no profiles, or a profile with an empty pane to the right:

```sh
prompt_file=$(mktemp) && cat > "$prompt_file" <<'PROMPT'
<prompt>
PROMPT
tb wt <branch> --pane-splits ",right" --pane-commands "" "claude --name \"\$(basename \"\$PWD\")\" \"\$(cat $prompt_file)\""
```

If the prompt already lives in a file, use that file's absolute path in place of `$prompt_file`.

- The new session sees none of this conversation. Write each prompt to stand alone: the goal, the scope, and what done looks like.
- Pane flags replace the profile's panes for that run, so `-p` can't add an agent to a profile. Rebuild its panes from the `tb wt -p` list instead: `new tab` is an empty first entry, `right of 1` is `right:1`, and `below 1` is `below:1`. Give one command per pane, in order, with `""` for an empty pane. Start `claude` in the pane that already runs it, else in the last empty pane, else in an extra `right` pane at the end. For example, a profile with `pnpm dev` right of 1 and an empty pane below 1 becomes `--pane-splits ",right:1,below:1" --pane-commands "" 'pnpm dev' "claude ..."`.
- The project's `postCreateCommands` run either way. Don't read the user's `tb-main-scripts.json` blindly, it has API keys. You shouldn't need to read it for this skill.
- Panes open only in iTerm2. Anywhere else, `tb` creates the worktree and prints an error instead of opening panes.
- Add other `claude` flags (such as `--model` or `--permission-mode`) only when asked.
- Each session is named after its worktree folder (`<repo>-wt-<branch>`). When the user asks you to check on or direct the sessions, find them with `ListAgents` and message them with `SendMessage`. Pass `notify_when_idle` to learn when one finishes instead of polling.

Finish with one line per worktree: its path, its branch, the profile used, if any, and whether an agent started.
