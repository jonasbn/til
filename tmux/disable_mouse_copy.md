# Disable Copy on Mouse Drag

With `set -g mouse on`, tmux handles mouse selection itself. A drag selects text and, depending on your configuration, copies it to the system clipboard. This can get in the way of the terminal's own copy on select, for example [Ghostty's](../ghostty/copy_on_select.md), and can overwrite your clipboard when you didn't mean to copy.

## Using agent-deck? Start here

If you run your sessions through `agent-deck` and a plain drag shows a **yellow** highlight that never reaches the clipboard, setting `mouse off` in `tmux.conf` will not help. `agent-deck` sets `mouse on` on every tmux session it creates, and a session-level value wins over the global one. Yellow is tmux's copy-mode selection, so it is tmux that has the mouse, not your terminal.

Compare the global value with the one on a session:

```bash
tmux show-options -g mouse
tmux show-options -t <session> mouse
```

A global `off` and a session `on` confirms it.

The fix is in the `agent-deck` configuration, `~/.config/agent-deck/config.toml`:

```toml
[tmux]
mouse = false
```

This tells `agent-deck` not to set `mouse` on its sessions. The option was added for [issue #730](https://github.com/asheshgoplani/agent-deck/issues/730), where it broke text selection in the VS Code terminal. Restart `agent-deck` so it reads the file.

The option only stops _new_ `mouse on` settings. Sessions that already have one keep it, so remove the session-level override and let them inherit the global value:

```bash
tmux list-sessions -F '#{session_name}' | grep '^agentdeck_' | while read -r s; do
  tmux set-option -t "$s" -u mouse
done
```

Then check that every session reports `off`, and drag over some text. It should now use the terminal's own selection, so copy it as you normally do in your terminal, for example `cmd+c` in Ghostty.

Tested with tmux 3.8 and `agent-deck` v1.16.42 on macOS.

### What you give up

With `mouse off`, tmux does not hand mouse events to the program in the pane. Expect that programs which handle the mouse themselves, like Claude Code in full-screen mode, no longer get clicks and drags, and that the mouse wheel no longer scrolls tmux history. Use the terminal's selection instead, and `prefix+[` for history.

If you need the mouse in tmux, the alternative is to leave `mouse on` and go around it with Shift+drag, see [Copy on Select in Ghostty](../ghostty/copy_on_select.md).

## Where the copying comes from

tmux copies in two ways:

1. **Mouse drag** - when the drag ends, `MouseDragEnd1Pane` in copy mode runs a copy command. A common binding pipes the selection to `pbcopy` on macOS:

   ```tmux
   bind-key -T copy-mode-vi MouseDragEnd1Pane send-keys -X copy-pipe-and-cancel "pbcopy"
   ```

2. **Double-click and triple-click** - the default bindings select a word or a line and run `copy-pipe-and-cancel`. With `set-clipboard` on, tmux sends that to the outer terminal using OSC 52, and it ends up on the system clipboard.

List the active bindings:

```bash
tmux list-keys | grep -E 'MouseDragEnd1Pane|DoubleClick1Pane|TripleClick1Pane'
tmux show -s set-clipboard
```

## Disabling it

Add this to your tmux configuration, after anything that sets up the bindings:

```tmux
unbind -T copy-mode    MouseDragEnd1Pane
unbind -T copy-mode-vi MouseDragEnd1Pane
set -g set-clipboard off
```

Reload the configuration:

```bash
tmux source-file ~/.tmux.conf
```

Now:

- A **plain drag** still highlights text in the pane, but copies nothing. tmux stays in copy mode, press `q` or `Escape` to leave it
- **Double-click and triple-click** copy into tmux's own paste buffer only (paste with `prefix+]`)
- **Shift+drag** goes around tmux and uses the terminal's own selection

## The trade-off with set-clipboard

`set-clipboard off` blocks _all_ OSC 52 clipboard writes, including those from programs running inside tmux, like Neovim over SSH or the copy command in some CLI tools.

tmux has three values and none of them blocks tmux's own copies while letting programs through:

- `on` - both tmux and programs inside tmux can set the clipboard
- `external` - only tmux's own copy commands set the clipboard
- `off` - nothing sets the clipboard

If you need programs to keep that ability, leave `set-clipboard on` and rebind double-click and triple-click so they only select. They are bound in three key tables, and all three copy:

- `copy-mode` - copy mode with emacs keys (the default `mode-keys`)
- `copy-mode-vi` - copy mode with vi keys
- `root` - a normal pane, not in copy mode. This is where most double-clicks land

The defaults are the same commands with `run-shell -d 0.3 ; send-keys -X copy-pipe-and-cancel` at the end. Drop that part:

```tmux
set -g set-clipboard on

unbind -T copy-mode    MouseDragEnd1Pane
unbind -T copy-mode-vi MouseDragEnd1Pane

bind -T copy-mode    DoubleClick1Pane select-pane \; send-keys -X select-word
bind -T copy-mode-vi DoubleClick1Pane select-pane \; send-keys -X select-word
bind -T copy-mode    TripleClick1Pane select-pane \; send-keys -X select-line
bind -T copy-mode-vi TripleClick1Pane select-pane \; send-keys -X select-line

bind -n DoubleClick1Pane select-pane -t = \; if -F "#{||:#{pane_in_mode},#{mouse_any_flag}}" { send-keys -M } { copy-mode -H ; send-keys -X select-word }
bind -n TripleClick1Pane select-pane -t = \; if -F "#{||:#{pane_in_mode},#{mouse_any_flag}}" { send-keys -M } { copy-mode -H ; send-keys -X select-line }
```

Check your own defaults first with `tmux list-keys | grep Click1Pane`, they can differ between tmux versions. The `if -F` part passes the click on to programs that have taken the mouse, like vim.

## Testing it

Test in a separate tmux server, so your running sessions are not affected. Run it from a terminal tab that is _not_ already inside tmux, otherwise the outer tmux gets the mouse first:

```bash
tmux -L copytest -f /path/to/test.conf new-session -s copytest
```

For each mouse action, put a known value on the clipboard, do the action, and see whether it changed:

```bash
printf %s "marker" | pbcopy
# double-click, triple-click or drag in the pane, then:
pbpaste
```

To check that programs can still write the clipboard, send an OSC 52 sequence from inside the pane:

```bash
printf '\e]52;c;%s\a' "$(printf osc52-ok | base64)"
pbpaste
```

With the bindings above, on tmux 3.8 in Ghostty:

| Action                  | Result                           |
| ----------------------- | -------------------------------- |
| Double-click            | clipboard unchanged              |
| Triple-click            | clipboard unchanged              |
| Plain drag              | clipboard unchanged              |
| OSC 52 from a program   | clipboard set                    |
| Shift+drag              | clipboard set by the terminal    |

Shift+drag only copies if the terminal copies on select itself. A running Ghostty does not pick up configuration changes on its own, so reload it with `cmd+shift+,` first.

Remove the test server afterwards:

```bash
tmux -L copytest kill-server
```

## The alternative: mouse off

`set -g mouse off` gives the mouse back to the terminal completely, so every plain drag uses the terminal's own selection. You lose mouse wheel scrolling through tmux history, clicking to focus a pane, and dragging pane borders to resize.

`set -g mouse off` is only the global default. A session can override it, and some session managers do, see [Using agent-deck? Start here](#using-agent-deck-start-here).

## A note on generated configuration

If part of your tmux configuration is written by a tool (an installer, a plugin or a session manager), put your overrides in a file you own that is sourced _after_ it. Otherwise the next update to that tool may overwrite them.

## Resources and References

- [tmux manual page](https://man.openbsd.org/tmux)
- [tmux Wiki: Clipboard](https://github.com/tmux/tmux/wiki/Clipboard)
- [Copy on Select in Ghostty](../ghostty/copy_on_select.md)
- [GitHub: asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)
- [GitHub agent-deck issue 730: Add option to disable mouse capture in tmux sessions](https://github.com/asheshgoplani/agent-deck/issues/730)
