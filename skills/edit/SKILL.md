---
name: edit
description: Open a Markdown file in the crimson.md app so that the user can edit it, wait until they close it, and then continue with their version. Use when the user wants to edit, correct, or comment on a plan, a spec, a draft, or a different Markdown file before you continue.
---

# Let the User Edit a Markdown File

1. Write your text to the file. Do this before you open it.
2. Run the command with `--wait`, in the background:

   ```bash
   crimson plan.md --wait
   ```

   The command ends when the user closes the document. This can take hours. If your tool has a time limit for a command, set the longest one.
3. Tell the user that the document is open, and that you continue after they save it and close the tab.
4. Do not change the file while the command runs. If you do, you can overwrite the work of the user.
5. When the command ends, read the file again. The text in the file is now the version of the user. Keep their changes.
6. If the user wrote questions or notes to you into the text, answer them or apply them. Then remove the notes from the text.
7. If the file did not change, tell the user that you found no changes.

If a time limit stopped the command, the document is still open. Run the same command again, and it waits for the same tab.

To show a document without waiting, use the `show` skill.

## If the Command Fails

- **`crimson` is not found.** Do not install or download anything. Tell the user that this skill uses the crimson.md desktop app and its `crimson` command, and give them this link: https://crimson.md/help/terminal-command. Tell them the path of the file, so that they can edit it in a different way.
- **The sandbox blocks the command.** Leave the sandbox on. Tell the user that the app did not open, and give them the path of the file. They can open the file in the app themselves. Ask them to tell you when they are done, and then continue with step 5.
- **There is no screen.** The command does not work in a cloud session, on a server, or through SSH. Tell the user, and do not try again.
