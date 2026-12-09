# Move tmux's Sockets Out of /tmp

By default `tmux` puts its server sockets in a directory under `/tmp`,
normally `/tmp/tmux-$UID`. Each socket there is one running `tmux` server,
and `tmux attach` finds it by looking in that same directory.

`/tmp` is not always a safe or stable place for this:

- It is world-writable (with the sticky bit set), so on a shared or
  multi-user machine it is a target for symlink and race-condition attacks
  against anything that creates files there by a predictable name.
- Some systems (and some `tmpwatch`/`systemd-tmpfiles` configurations)
  periodically clean out `/tmp`, which can silently kill the socket for a
  session that is still running.
- Sandboxes, containers, and some CI runners mount `/tmp` with restrictive
  permissions, or wipe it between steps, which breaks `tmux` in ways that
  are hard to diagnose.

`tmux` honours the `TMUX_TMPDIR` environment variable for this. Point it at
a directory you control, and make sure the directory exists before `tmux`
starts:

```sh
# tmux
export TMUX_TMPDIR="$HOME/.tmux-tmp"
mkdir -p "$TMUX_TMPDIR"
```

Put this in your shell startup file (`~/.zshrc` or `~/.bashrc`) so it is set
before any `tmux` invocation, whether you start `tmux` by hand or another
tool starts it for you.

## Why this matters for agent-deck

[agent-deck](https://github.com/jonasbn/agent-deck) manages terminal
sessions for AI coding agents, and each session it tracks typically runs
inside its own `tmux` pane or window. With many agent-deck sessions coming
and going, having their backing `tmux` sockets sit in a directory you own
and control is more predictable than sharing the default `/tmp` location
with every other process on the machine — it avoids collisions with
cleanup jobs and keeps the sockets agent-deck depends on in a place that
will not be swept out from under a running session.

## Resources and References

- [tmux man page: `TMUX_TMPDIR`](https://man.openbsd.org/tmux#TMUX_TMPDIR)
- [Use tmux](use_tmux.md)
