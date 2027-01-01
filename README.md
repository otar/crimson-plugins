# crimson.md for Coding Agents

Coding agents write their plans and reports in Markdown. With this plugin, your agent opens these files in the [crimson.md](https://crimson.md) app on your computer. It can wait while you edit a plan, and then it continues with your version. It can also make a PDF of a report.

The plugin works with Claude Code, Codex, GitHub Copilot, Cursor, and Google Antigravity.

## Before You Start

You need the free crimson.md app for Mac, Windows, or Linux, and its `crimson` command. [Install the app and the command](https://crimson.md/help/terminal-command#install-the-command).

The app needs a screen, so the plugin does not work in cloud sessions or on a server.

## Install the Plugin

Run the commands for your agent, and then start a new session.

Claude Code:

```bash
claude plugin marketplace add otar/crimson-plugins
claude plugin install crimson-md@crimson-md
```

Codex:

```bash
codex plugin marketplace add otar/crimson-plugins
codex plugin add crimson-md@crimson-md
```

GitHub Copilot:

```bash
copilot plugin marketplace add otar/crimson-plugins
copilot plugin install crimson-md@crimson-md
```

Google Antigravity:

```bash
agy plugin install https://github.com/otar/crimson-plugins
```

Cursor:

```bash
git clone https://github.com/otar/crimson-plugins ~/.cursor/plugins/local/crimson-md
```

## Ask Your Agent

You can ask in your own words:

- "Show me the plan in crimson.md." The finished document opens in the app. When the agent changes the file, you see the new text after a few seconds.
- "Let me edit the spec before you start." The document opens, and the agent waits. Make your changes, save them, and close the tab. The agent then reads your version.
- "Make a PDF of report.md." The PDF goes into the folder of the report. The agent can also make a Word, HTML, EPUB, or PNG file.

In Claude Code, you can also type `/crimson-md:show`, `/crimson-md:edit`, or `/crimson-md:export`, and then the name of the file.

If you want to see each plan, tell your agent in its own instructions (`CLAUDE.md` or `AGENTS.md`), for example "Show me each plan in crimson.md before you start to work".

## What the Plugin Does on Your Computer

The plugin has three text files with instructions for the agent, and no program code. They tell the agent to run these commands:

| Skill    | Command                                | Result                                       |
| :------- | :------------------------------------- | :------------------------------------------- |
| `show`   | `crimson plan.md --view preview`       | Opens the finished document                  |
| `edit`   | `crimson plan.md --wait`               | Opens the document and waits until you close it |
| `export` | `crimson export report.md --to pdf`    | Makes a file next to the document            |

The plugin sends nothing to a server, and the crimson.md app keeps your documents on your computer. The [privacy policy](https://crimson.md/privacy) has the details about the app.

## If It Does Not Work

- The agent says that it cannot find `crimson`: open the app, and select **Install the crimson command** in the **File** menu. Then start a new terminal window and a new session of the agent.
- The sandbox of the agent blocks the command: leave the sandbox on, and open the file in crimson.md yourself. The app can also export it, with the **Export** menu.

You can write to [hello@crimson.md](mailto:hello@crimson.md) if you have a question or find a problem.

## License

The files of this plugin have the [MIT license](LICENSE). The license does not include the crimson.md app.
