# Recovering agent-deck Sessions After tmux Dies

Every [agent-deck](https://github.com/asheshgoplani/agent-deck) session records
an _ownership receipt_ when it spawns: the pid of the pane process it started,
bound to that process's start identity. agent-deck only ever signals a process
that still matches that receipt exactly — nothing else is touched.

If the underlying `tmux` server dies unexpectedly (killed, host reboot, or its
socket swept away — see [Move tmux's sockets out of /tmp](../tmux/custom_tmux_tmpdir.md)),
that receipt can go stale: the pane process it pointed at may be gone, orphaned,
or simply unverifiable. agent-deck gives you a small toolbox to put a session
back into a known state rather than leaving it stuck.

## Inspecting and fixing a single session

```sh
# Read-only: show the receipt and what it currently verifies against
agent-deck session ownership inspect <id>

# Terminate every process the receipt owns, verify, then clear the receipt
agent-deck session ownership reconcile <id>

# If the pane is still running (or its state could not be checked),
# reconcile refuses silently unless you confirm:
agent-deck session ownership reconcile <id> --yes

# Discard a receipt that can't be verified either way, without
# signalling any process
agent-deck session ownership abandon <id>
```

`reconcile` is the one to reach for after a crash: it clears the "process I
thought I owned no longer makes sense" state so the session can be restarted
cleanly.

Two related commands cover the other crash shapes:

- `agent-deck session revive --all` — the tmux server survived but a
  session's control pipe was killed (common after an SSH logout on
  Linux/systemd hosts). Rebuilds the pipe without touching the process.
- `agent-deck fleet status` / `agent-deck fleet recover --yes` — every
  managed pane died at once (tmux server killed outright, host reboot, an
  auth cascade that took every agent down together). `status` reports what
  is down; `recover --yes` restarts the down sessions one at a time,
  verifying each boot.

## Reconciling more than one session at once

`ownership reconcile` takes a single id, so after a crash that leaves several
sessions stuck you need to fan it out. List every session id and feed it
through:

```sh
agent-deck list --json | jq -r '.[].id' | xargs -n 1 agent-deck session ownership reconcile
```

That runs it against the whole fleet, which is fine for a quick sweep but will
stop on any session whose pane is still alive and needs `--yes`. A more
targeted version reconciles only the sessions actually reporting an error
state, and confirms upfront:

```sh
agent-deck list --json \
  | jq -r '.[] | select(.status == "error") | .id' \
  | xargs -n 1 agent-deck session ownership reconcile --yes
```

Run `agent-deck session ownership inspect <id>` on a couple of ids first if
you want to see what will happen before reconciling the whole batch.

## Resources and References

- [GitHub: asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)
- [GitHub agent-deck issue #1873: ownership receipts](https://github.com/asheshgoplani/agent-deck/issues/1873)
- [Move tmux's sockets out of /tmp](../tmux/custom_tmux_tmpdir.md)
