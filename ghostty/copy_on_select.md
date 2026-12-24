# Copy on Select

On **macOS**, selecting text in Ghostty does _not_ copy it to the clipboard by default. You have to press `cmd+c`, or turn on `copy-on-select`.

Check what your Ghostty is actually using:

```bash
ghostty +show-config --default | grep copy-on-select
```

```text
copy-on-select = none
```

The default is `primary` on Linux and `none` on everything else, macOS included.

## Enabling it

Add this to your Ghostty configuration, for example `~/.config/ghostty/config`:

```text
copy-on-select = clipboard
```

Then reload the configuration with `cmd+shift+,` or restart Ghostty, and validate it:

```bash
ghostty +validate-config
ghostty +show-config | grep copy-on-select
```

## The values

Ghostty 1.4.0 made the setting more than a boolean:

| Value       | Linux                       | macOS            |
| ----------- | --------------------------- | ---------------- |
| `none`      | no copy                     | no copy          |
| `primary`   | selection clipboard         | no effect        |
| `clipboard` | system clipboard            | system clipboard |
| `both`      | selection + system          | system clipboard |
| `true`      | same as `primary`           | same as `clipboard` |
| `false`     | same as `none`              | same as `none`   |

Use `clipboard` on macOS. It says what it does, and it doesn't rely on what `true` happens to mean on the platform.

Inside tmux this only works for a plain drag if nothing else is capturing the mouse, see below.

## When it seems to work only sometimes

If selecting text _sometimes_ copies and sometimes doesn't, check whether you are inside a terminal multiplexer like **tmux**. With `set -g mouse on`, tmux takes the mouse away from Ghostty, so any copying you see is done by tmux, not Ghostty.

The highlight colour tells you who has the mouse. Ghostty's own selection uses your `selection-background`. tmux's copy mode uses its `mode-style`, which is yellow by default (`tmux show-options -gv mode-style`). A yellow highlight that never reaches the clipboard means tmux has the mouse, not Ghostty.

If tmux has the mouse even though `mouse off` is set in `tmux.conf`, a session manager is overriding it for each session. For `agent-deck` the fix is in its own configuration: set `mouse = false` under `[tmux]`, see [Using agent-deck? Start here](../tmux/disable_mouse_copy.md#using-agent-deck-start-here). That is the fix to prefer, and it needs no Ghostty setting at all.

Until then, hold **Shift** while dragging to go around tmux (or any program that has taken the mouse, like vim or Claude Code) and use Ghostty's own selection. With `copy-on-select = clipboard` that copies every time. This depends on `mouse-shift-capture = false`, which is the default.

Shift+drag selects what is on the screen, so with side-by-side tmux panes it grabs text from both. Zoom the pane first with `prefix+z`.

See [Disable copy on mouse drag in tmux](../tmux/disable_mouse_copy.md) for the tmux side.

## Fallback: turn off mouse-reporting

If you cannot fix it at the source, you can stop Ghostty from forwarding the mouse to programs at all, so none of them can take it:

```text
mouse-reporting = false
```

Reload with `cmd+shift+,`. A plain drag now always does Ghostty's own selection, whatever tmux or another program asks for. With `copy-on-select = clipboard` the text is on the clipboard as soon as you release the mouse button.

The trade-off: programs that use the mouse, like `vim`, `lazygit` and `htop`, no longer get clicks, scrolling or drags.

Claude Code is affected too. In full-screen mode (`"tui": "fullscreen"` in its settings) it handles mouse selection and copy itself. With `mouse-reporting = false` that stopped working, and it worked again after setting `mouse-reporting` back to `true`.

Because of this, fix the cause where you can and leave `mouse-reporting` at its default (`true`).

The two settings work together. Tested on macOS in an `agent-deck` tmux session, before the `agent-deck` fix above, with:

```text
copy-on-select = clipboard
mouse-reporting = false
```

A plain drag put the text on the clipboard without pressing `cmd+c`. To test it yourself, put a known value on the clipboard (`echo before | pbcopy`), drag over other text, and run `pbpaste`.

If you would rather copy explicitly, so nothing is copied by accident, keep `copy-on-select = none` and press `cmd+c` after selecting.

## Related settings

- `clipboard-trim-trailing-spaces` - trims trailing spaces from what is copied (default `true`)
- `clipboard-write` - whether programs may write to the clipboard using OSC 52 (default `allow`)
- `clipboard-read` - whether programs may read the clipboard (default `ask`)

## Resources and References

- [Ghostty Documentation: Configuration reference, copy-on-select](https://ghostty.org/docs/config/reference#copy-on-select)
- [Ghostty Documentation: Configuration reference, mouse-reporting](https://ghostty.org/docs/config/reference#mouse-reporting)
- [Ghostty Documentation: Configuration reference, mouse-shift-capture](https://ghostty.org/docs/config/reference#mouse-shift-capture)
- [Ghostty Documentation: Configuration](https://ghostty.org/docs/config)
- [Disable copy on mouse drag in tmux](../tmux/disable_mouse_copy.md)
- [GitHub agent-deck issue 730: Add option to disable mouse capture in tmux sessions](https://github.com/asheshgoplani/agent-deck/issues/730)
