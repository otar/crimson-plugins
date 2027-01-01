# crimson.md for Coding Agents

Coding agents write their plans and reports in Markdown. With this plugin, your agent opens these files in the [crimson.md](https://crimson.md) app on your computer. It can wait while you edit a plan, and then it continues with your version. It can also make a PDF of a report.

## Before You Start

The plugin uses the free crimson.md app for Mac, Windows, or Linux, and the `crimson` command of this app. You must have both on your computer. The plugin does not install them. The [help page about the command](https://crimson.md/help/terminal-command) has more information.

The app needs a screen, so the plugin does not work in cloud sessions or on a server.

## Ask Your Agent

You can ask in your own words:

- "Show me the plan in crimson.md." The finished document opens in the app. When the agent changes the file, you see the new text after a few seconds.
- "Let me edit the spec before you start." The document opens, and the agent waits. Make your changes, save them, and close the tab. The agent then reads your version.
- "Make a PDF of report.md." The PDF goes into the folder of the report. The agent can also make a Word, HTML, EPUB, or PNG file.

In Claude Code, you can also type `/crimson-md:show`, `/crimson-md:edit`, or `/crimson-md:export`, and then the name of the file.

## What the Plugin Does on Your Computer

The plugin has three text files with instructions for the agent, and no program code. The agent runs these commands when you ask for a document:

| Skill    | Command                                | Result                                       |
| :------- | :------------------------------------- | :------------------------------------------- |
| `show`   | `crimson plan.md --view preview`       | Opens the finished document                  |
| `edit`   | `crimson plan.md --wait`               | Opens the document and waits until you close it |
| `export` | `crimson export report.md --to pdf`    | Makes a file next to the document            |

The plugin installs nothing, and it does not change the settings of your computer or of your agent. It sends nothing to a server, and the crimson.md app keeps your documents on your computer. The [privacy policy](https://crimson.md/privacy) has the details about the app.

## If It Does Not Work

- The agent says that it cannot find `crimson`: the app or its command is not on your computer. The [help page about the command](https://crimson.md/help/terminal-command) has more information.
- The sandbox of the agent blocks the command: leave the sandbox on, and open the file in crimson.md yourself. The app can also export it, with the **Export** menu.

You can write to [hello@crimson.md](mailto:hello@crimson.md) if you have a question or find a problem.

## Other Agents

The plugin also works with Codex, GitHub Copilot, Cursor, and Google Antigravity. The [help page about coding agents](https://crimson.md/help/coding-agents) has the details.

## License

The files of this plugin have the [MIT license](LICENSE). The license does not include the crimson.md app.
