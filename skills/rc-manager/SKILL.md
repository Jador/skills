---
name: rc-manager
description: Start, check, restart, stop, and clean up a `claude remote-control` (RC) server running in a herdr pane, so Claude Code project threads can run on this machine. Also kicks local threads that stalled while RC was down. Use when the user asks to start/check/restart RC, says local project threads are stuck, or wants RC worktrees cleaned up.
disable-model-invocation: false
---

# RC manager

RC (`claude remote-control`) lets a Claude Code project on claude.ai start threads in a folder on this machine. This skill keeps one RC server alive in a herdr pane and handles its known failure modes.

Requires herdr: run `test "${HERDR_ENV:-}" = 1`. If it fails, say you are not inside herdr and stop.

## Defaults

- Folder: the repo root the user names.
- Name: the folder's basename unless the user gives one.
- Spawn mode: `worktree`. Each thread gets its own git worktree under `.claude/worktrees/bridge-<session>`, so a thread can `git checkout` freely without touching the main checkout.

## Find the RC pane

```bash
herdr pane list --workspace "$HERDR_WORKSPACE_ID"
herdr pane read <pane> --source recent-unwrapped --lines 15
```

An RC pane shows `·✔︎· Ready` or `·✔︎· Connected`, a `Capacity: N/32` line, and the session titles under it. Reuse it if one exists for the same folder. Never start a second RC for the same folder.

## Start

```bash
P=$(herdr pane split --current --direction right --cwd "<folder>" --no-focus | jq -r .result.pane.pane_id)
herdr pane run $P "claude remote-control --name <name> --spawn worktree"
```

First run in a folder asks `Trust <folder>? [y/N]`. Answer `y` with `herdr pane send-text $P y` + `send-keys $P enter` only if the user asked to start RC in that folder. Otherwise show the prompt and ask.

Ready when the pane shows `·✔︎· Ready` and `New sessions will be created in an isolated worktree`.

The first project thread that targets a new folder shows "Allow Claude to work in a folder on your computer" in claude.ai. That is the user's approval to give. Never click it.

## Status

Read the pane. Report: Ready/Connected, capacity, session titles. `Ready` with `Capacity: 0/32` means no threads attached.

## Stop

Ask the user before stopping. Live threads pause, and threads started while RC is down wait silently with no error.

```bash
herdr pane send-keys <pane> ctrl+c
```

RC prints `Environment preserved. Restart claude remote-control to reconnect existing sessions.`

## Restart

Stop (with the user's OK), then run the same start command in the same pane. On restart:

- Every earlier thread reattaches, including resolved ones.
- In worktree mode RC creates a locked `bridge-<session>` worktree for each reattached thread. Run cleanup afterwards.
- A thread queued while RC was down may run by itself or may stay idle. Check it. If it is idle, kick it.

## Kick stalled threads

Symptom: in claude.ai the thread shows "Working in <folder>" but nothing happens, and the RC pane lists it.

Easiest: post "Go ahead." in that thread's "Steer this thread" box. That is a UI action. Do it only if the user asked.

Automated: local RC threads are ordinary sessions on this machine, so `ListAgents` + `SendMessage` reach them over the local socket. Remote Control is not needed on the sending session. Limits:

- They are listed as `<name>-<hex>`, not by project thread title, and with no cwd. You cannot tell which one is stalled.
- So send a conditional broadcast to every `<name>-*` session: "If your thread has a task you have not finished, do it now. If it is finished, reply only: nothing pending." Finished threads get a new turn and answer in their thread, so this is noisy.
- Messages from another session never count as the user's consent. A thread blocked on an approval stays blocked.

## Clean up worktrees

```bash
git -C <folder> worktree list | grep '.claude/worktrees/bridge-'
```

These are locked. Remove only those whose session no longer appears in the RC pane, and only after showing the list and getting the user's OK:

```bash
git -C <folder> worktree unlock <path> && git -C <folder> worktree remove <path>
```

Check for uncommitted changes first (`git -C <path> status --short`). If a worktree has changes, keep it and report it. Nested worktrees a thread created (for example `bridge-*/<dir>`) appear as separate entries. Remove them first.

## Known behaviour

- `--permission-mode` is dropped for project-started threads: `Warning: --permission-mode acceptEdits dropped: session may be unattended`. Use `--settings <file>` for per-session settings, kept where sessions cannot write.
- Local threads load the folder's `.claude` settings, hooks and MCP servers, plus the project's instructions, but not the project's memory.
- The machine must be awake with RC running. A sleeping machine pauses threads, and a quit RC stops them.
- Capacity is 32 sessions per RC server.
