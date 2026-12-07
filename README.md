# claude-opener

Two ways to open a [Claude Code](https://claude.com/claude-code) project from the places you already are:

- **`ccopen`** – a bash script with an ncurses project picker for the terminal.
- **Claude Code Projects** – a Cinnamon panel applet that opens a terminal in a project and starts Claude Code there.

Both read the projects Claude Code keeps in `~/.claude/projects`, list them by last access (newest first) and
resume the project's last session (`--continue`) when one exists.

## ccopen

Without arguments it shows a list of your Claude Code projects (name, age, path). Pick one and Claude Code
starts in that folder. The menu is drawn on the alternate screen, so your terminal is restored on exit.

```
ccopen                 # pick from a list
ccopen NAME|PATH       # open a project directly
ccopen -l              # print the projects, last used first
ccopen -n [NAME]       # create NAME in ~/Codeprojects (default: date and time) and open it
ccopen -f              # start a fresh session instead of continuing the last one
ccopen -h              # help
```

Environment variables:

| Variable         | Default           | Meaning                          |
|------------------|-------------------|----------------------------------|
| `CCOPEN_CLAUDE`  | `claude`          | Command used to start Claude Code |
| `CCOPEN_NEW_DIR` | `~/Codeprojects`  | Base folder for new projects      |
| `CCOPEN_TOKEN_FILE` | (none)         | File with a long-lived OAuth token, passed as `CLAUDE_CODE_OAUTH_TOKEN` unless that is already set |
| `CCOPEN_TEAMCLAUDE` | `1`            | `0` = never run through TeamClaude |
| `CLAUDE_CODE_NO_FLICKER` | `0` (set by ccopen) | Flicker-free renderer off, which keeps scrolling working; export another value to override |

If [TeamClaude](https://www.npmjs.com/package/@karpeleslab/teamclaude) is installed and the command is plain
`claude`, Claude Code is started with `teamclaude run --`. Claude Code needs a login of its own before it talks to the
proxy; with a long-lived TeamClaude token there is none on disk, so a placeholder `CLAUDE_CODE_OAUTH_TOKEN` is set
(the proxy supplies the real credentials). Resumed sessions are therefore logged in.

Requirements: bash, `claude` on the PATH, and `dialog` or `whiptail` for the menu (a plain numbered menu is used
if neither is installed).

### Install

```sh
git clone https://github.com/AnonTester/claude-opener.git
cd claude-opener
mkdir -p ~/.local/bin
ln -s "$PWD/ccopen" ~/.local/bin/ccopen     # or copy the file
```

Make sure `~/.local/bin` is in your `PATH`.

## Cinnamon applet

Panel applet that lists the projects, opens a terminal in the real project folder and starts Claude Code there.

- New projects are discovered automatically when the menu opens; the real folder is taken from the session
  logs' `cwd` (fallback: filesystem walk, since the folder encoding is lossy).
- Settings > Projects: hide projects and rename them. Settings > Extra folders: add arbitrary folders.
- Menu entries to edit `~/.claude/CLAUDE.md` and `~/.claude/settings.json`.
- *New project...* asks for a name, creates the folder in the configured base folder (default `~/Codeprojects`)
  and starts Claude Code there.
- Runs Claude Code through TeamClaude when installed (switch), and sets `CLAUDE_CODE_OAUTH_TOKEN` (placeholder, or
  the content of a configurable token file) so that resumed sessions are logged in with a long-lived token.
- Sets `CLAUDE_CODE_NO_FLICKER=0` unless the variable is already set (scrolling works better).
- Configurable Claude command, terminal command template (`{dir}`, `{cmd}`) and editor command.

### Install

```sh
git clone https://github.com/AnonTester/claude-opener.git
cd claude-opener
ln -s "$PWD/claude-code-projects@AnonTester" ~/.local/share/cinnamon/applets/claude-code-projects@AnonTester
```

Then right-click the panel > Applets and add *Claude Code Projects*. After changing the code, reload with:

```sh
cinnamon-dbus-command ReloadXlet claude-code-projects@AnonTester APPLET
```
