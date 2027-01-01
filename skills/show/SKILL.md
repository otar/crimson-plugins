---
name: show
description: Show the user a Markdown file as a finished document in the crimson.md app on their computer. Use when the user asks to see, open, or preview a Markdown file, for example a plan, a spec, or a report, or when they name crimson.md or Crimson.
---

# Show a Markdown File

Run the `crimson` command with the path of the file:

```bash
crimson plan.md --view preview
```

The command ends at once, and the document opens on the screen of the user. If you change the file later, the app loads the new text after a few seconds. Do not run the command again for that.

- If the text is not in a file yet, write it to a `.md` file first.
- To open more than one file, give all the paths in one command.
- If the user wants to see the Markdown source too, use `--view split`.
- If the user wants to edit the file before you continue, use the `edit` skill.

## If the Command Fails

- **`crimson` is not found.** Do not install or download anything. Tell the user that this skill uses the crimson.md desktop app and its `crimson` command, and give them this link: https://crimson.md/help/terminal-command. Tell them the path of the file, so that they can open it in a different way.
- **The sandbox blocks the command.** Leave the sandbox on. Tell the user that the app did not open, and give them the path of the file. They can open the file in the app themselves.
- **There is no screen.** The command does not work in a cloud session, on a server, or through SSH. Tell the user, and do not try again.
