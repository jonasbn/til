# A VS Code profile for viewing Markdown in preview mode

By default, opening a `.md` file in VS Code opens the raw text editor, not the rendered preview. I wanted a quick way
to open a Markdown file straight into preview, without changing that default for every other project — a
[profile](https://code.visualstudio.com/docs/configure/profiles) is the right tool for this, since its settings only
apply when you launch with that profile.

## Set it up

1. Create the profile by launching it once — VS Code creates an empty profile automatically if the name doesn't
   exist yet:

   ```bash
   code --profile "MarkdownReader"
   ```

2. In that window, open the Command Palette and run **Preferences: Open User Settings (JSON)**. Because this window
   is running under the `MarkdownReader` profile, this opens that profile's own `settings.json`, not your main one.
3. Add:

   ```json
   {
     "workbench.editorAssociations": {
       "*.md": "vscode.markdown.preview.editor"
     }
   }
   ```

`workbench.editorAssociations` maps a file glob to the editor that should open it by default. `vscode.markdown.preview.editor`
is the built-in Markdown preview editor's id, rather than the default text editor.

## Use it

```bash
code --profile "MarkdownReader" path/to/your/file.md
```

Opens the file directly in preview. Your other profiles (and the default one) are untouched — this association only
exists inside `MarkdownReader`.

## Shell alias

```bash
alias mdview='code --profile "MarkdownReader"'
```

```bash
mdview README.md
```

## Resources and References

- [VS Code Documentation: Profiles](https://code.visualstudio.com/docs/configure/profiles)
- [VS Code Documentation: User and Workspace Settings](https://code.visualstudio.com/docs/getstarted/settings)
