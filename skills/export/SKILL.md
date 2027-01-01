---
name: export
description: Make a PDF, HTML, Word (docx), EPUB, or PNG file from a Markdown file with the crimson.md app. Use when the user asks to export or convert a Markdown file to one of these formats, or asks for a PDF of a document that is in Markdown.
---

# Export a Markdown File

Run `crimson export` with the path of the file and the format:

```bash
crimson export report.md --to pdf
```

The formats are `pdf`, `html`, `docx`, `epub`, and `png`. The new file goes into the same folder, with the same name and the new extension. The command prints its path. Give this path to the user.

- The command replaces an old file with the same name and does not ask. If the old file is not from you, ask the user first.
- If the text is not in a file yet, write it to a `.md` file first.
- The file gets the theme that the user selected in the app. Use `--theme <name>` or `--template <name>` only if the user names a theme or a PDF template.
- If the command ends with the exit code 1, it made no file. Read its message, and tell the user what is wrong.

## If the Command Fails

- **`crimson` is not found.** Do not install or download anything. Tell the user that this skill uses the crimson.md desktop app and its `crimson` command, and give them this link: https://crimson.md/help/terminal-command.
- **The sandbox blocks the command.** Leave the sandbox on. Tell the user that there is no new file, and give them the path of the Markdown file. They can open it in the app and use the **Export** menu.
- **There is no screen.** The command does not work in a cloud session, on a server, or through SSH. Tell the user, and do not try again.
