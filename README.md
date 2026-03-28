# jobmux

tmux-based background job manager for coding agents.

Agent processes crash and restart — but your background tasks shouldn't die with them. jobmux runs commands in tmux sessions so they survive agent restarts, and humans can `attach` to inspect or intervene.

## Design

- **No state of its own** — session existence, status, and logs are all managed by tmux
- **Minimal** — thin wrapper around tmux commands, nothing more

## Install

```bash
ln -s /path/to/jobmux/jobmux ~/.local/bin/jobmux
```

Requires: `bash`, `tmux`

## Usage

```
jobmux spawn <name> <command...>     Run command in background
jobmux list                          List jobs in current directory
jobmux tail [-f] [-n N] <name>       Show output (default: last 10 lines)
jobmux kill <name>                   Stop a job
jobmux attach <name>                 Attach to job's tmux session
jobmux clean                         Kill all jobmux sessions
```

Jobs are scoped to the working directory — `list` only shows jobs spawned from `$PWD`.
