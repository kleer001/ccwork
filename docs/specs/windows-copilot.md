# ccwork on Windows and on GitHub Copilot CLI

Status: plan. Nothing here is built.
Supersedes: `docs/roadmap-cross-platform.md` (phase 2 deletes it).

ccwork runs on Linux with X11 and drives Claude Code only. This plan makes
ccwork run on Windows 10 1809+ and Windows 11, and drive GitHub Copilot CLI
next to Claude Code, on both platforms.

## 1. Decisions

| Question | Decision | Reason |
|---|---|---|
| Terminal on Windows | xterm.js in a `QWebEngineView`, fed by ConPTY through `pywinpty` | XEmbed has no Windows counterpart. `SetParent` on a console window fails when Windows Terminal is the default terminal, because conhost hands the session to Windows Terminal. VS Code uses the same stack (xterm.js + ConPTY). |
| Terminal on Linux | The same xterm.js widget, fed by the stdlib `pty` module. XEmbed and `xterm` go. | One terminal path. Two paths double every terminal feature and every test. The swap also removes `x11.py`, the `XGrabKey` filter, the XTEST input, the `/dev/pts` OSC writes and the `xcb` forcing, and ccwork runs on native Wayland. |
| Linux PTY library | stdlib `pty` + `os` | `ptyprocess` has had no release since 0.7.0 (2020-12-28). |
| Windows PTY library | `pywinpty` 3.1.x | Maintained, MIT, wheels carry their own `conpty.dll` and `OpenConsole.exe`, so the ConPTY version does not depend on the Windows build. |
| Bridge Python ↔ xterm.js | `QWebChannel` | In-process. No port, no token, no firewall question. |
| Agent support | An agent adapter per CLI (`claude`, `copilot`). The sidebar model keeps one internal event vocabulary. | The badge table, the clear rules and the reorder rules stay in one place (`RepoListModel.apply_hook_event`). Each adapter only maps names and fields. |
| Copilot hook format | PascalCase event names in a user-level hook file | A PascalCase name gets the snake_case, "VS Code compatible" payload (`session_id`, `hook_event_name`, `notification_type`). That is the Claude Code field shape, so the adapter maps event names and few fields. |
| Copilot hook command | The `exec` + `args` form, with the absolute path of the sink | `exec` runs no shell, so no PowerShell execution policy applies. |
| `bin/` scripts | One Python implementation of each, as `pyproject.toml` console scripts | Windows has no bash. Two copies (bash and PowerShell) of the sink, the wrapper and the installer are a DRY defect. |
| Shell in a Windows row | PowerShell 7 (`pwsh`) | Copilot CLI needs PowerShell 6 or later. |
| Desktop notification | The GUI sends it, not the sink | The GUI runs whenever a row's agent runs. The sink then needs no settings parser and no platform toast code. |
| Installer | `ccwork install` / `ccwork uninstall` (Python), for both platforms | It writes the Claude hooks into `~/.claude/settings.json` and the Copilot hooks into their own file. `install.sh` and `bootstrap.sh` go. |
| Distribution | `uv tool install git+https://github.com/kleer001/ccwork`, then `ccwork install` | One command on both platforms. No admin. |

Rejected options:

| Option | Reason it is rejected |
|---|---|
| Keep xterm + XEmbed on Linux beside the new widget | Two terminal paths (see above). |
| `termqt`, `pyte` + own renderer | A full-screen Ink TUI needs a mature emulator. `pyte` puts every emulator bug on ccwork. |
| QTermWidget | Linux only, C++, no PySide6 bindings, GPL. |
| ccwork in WSL2 with WSLg | The repos, the toolchain and Copilot CLI live on the Windows side. Many company laptops disable WSL. |
| Copilot ACP server mode (`copilot --acp`) in place of hooks | Public preview. Its tool, permission and title update types are not documented. ccwork would also have to draw the whole agent UI. |

## 2. Gate 0: probe the work laptop

Do this before any code. Each row that fails changes the plan.

| Check | Command | Pass | If it fails |
|---|---|---|---|
| Permission to run a personal tool | Ask IT or the manager | Yes | Stop. Develop in a Windows VM only. |
| Copilot CLI is allowed | `copilot --version`, then start a session | A session starts | The enterprise disabled the CLI. Claude Code support only. |
| Hooks load | Put a hook file that logs `SessionStart` into `%USERPROFILE%\.copilot\hooks\` | The log appears | Policy blocks user hooks. Ask IT, or use the repo `.github/hooks/` path. |
| PowerShell | `pwsh -v`; `$ExecutionContext.SessionState.LanguageMode`; `Get-ExecutionPolicy -List` | 7.x, `FullLanguage` | Constrained Language Mode: test the row init script (section 5.4) under it. |
| User-folder executables run | `uv python install 3.12`, then run that `python.exe` | It runs | AppLocker or WDAC blocks user folders. Use the IT-approved Python and a venv in an allowed folder. |
| QtWebEngine runs | `uv run --with PySide6 python -c` with a short `QWebEngineView` window | A page shows | EDR blocks `QtWebEngineProcess.exe`. Ask IT for an exception. No other terminal path exists. |
| Git | `git --version` | Git for Windows | Install it per user. |

## 3. Development setup

- Develop phases 1 to 3 on Linux. Copilot CLI runs on Linux too
  (`npm install -g @github/copilot`). It needs a Copilot plan on a personal
  GitHub account that includes the CLI.
- Develop phase 4 in a Windows 11 VM (`quickget windows 11` with quickemu),
  with `winget install GitHub.Copilot` and `winget install Microsoft.PowerShell`.
- Use the work laptop for gate 0 and phase 5 only.

## 4. Phase 1: spikes

Throwaway code in `tmp/spikes/`. Each spike ends with a written result in
the spike folder.

### 4.1 Spike A: the xterm.js terminal on Linux

A `QWebEngineView` with vendored `@xterm/xterm` 6.x and the `fit`,
`unicode11`, `webgl` and `web-links` addons, fed by `pty.fork()` running
bash. Run Claude Code and Copilot CLI in it for a real work session.

Pass when all of these hold:

- The full-screen TUI of each agent shows no tear and no flicker that xterm
  does not also show. Check that xterm.js handles synchronized output
  (`CSI ? 2026 h`); Claude Code users report flicker on Windows terminals
  without it.
- `cat` of a 50 MB file does not freeze the GUI. Output goes to JS in
  batches (one batch for each 8 ms of reads), not one call for each read.
- A key press shows with no lag that a person can feel.
- `attachCustomKeyEventHandler` catches `Ctrl+Shift+P`, `F1`, `Ctrl+Tab`,
  `Ctrl+Z` and the zoom keys before xterm.js does, and sends each to Python.
  This replaces `XGrabKey`. It also avoids QTBUG-81206, in which web content
  takes single-key shortcuts from `QShortcut`.
- Copy, paste (bracketed paste through `term.paste`), IME input, mouse
  report and resize (`TIOCSWINSZ`) work.
- Writing `\x1a` to the PTY suspends `claude` (the line discipline sends
  `SIGTSTP`).

If spike A fails, stop and report. There is no second Windows terminal path.

### 4.2 Spike B: the Copilot CLI hook capture

A hook file in `~/.copilot/hooks/` that registers each Copilot event, in
PascalCase and in camelCase, with a command that appends its stdin, its
argv and its environment to a log. Run a scripted session: a prompt, a
tool that asks for permission, an allowed tool, a subagent, `/compact`, a
failed turn, `/rename`, `/exit`, then a session ended by Ctrl+C, then
`copilot --resume=<id>`.

Write down:

1. The exact PascalCase name of each event, and its snake_case payload.
2. The stdin of `PermissionRequest`, and what a hook that prints nothing
   and exits 0 does to the permission prompt.
3. Whether the hook process inherits `CCWORK_ROW_ID` and `CCWORK_GUI`
   from the terminal. If not, the hook `env` field with variable expansion
   carries them.
4. The order of `errorOccurred`, `agentStop` and `sessionEnd` on a failed
   turn.
5. Whether `SubagentStart` carries `agent_id`.
6. Where `/rename` stores the title, and whether any payload carries it.
7. The session id format, and whether `--resume=<id>` works from a new
   shell.
8. The time from hook start to exit for the Python sink (target: under
   150 ms on Windows, under 60 ms on Linux).

### 4.3 Spike C: Windows

In the VM: the spike A widget on `pywinpty` running `pwsh` and `copilot`;
a hook command that writes one line to the `QLocalServer` pipe; a toast
through `QSystemTrayIcon.showMessage`. Check `QLocalServer.fullServerName()`
for the real pipe path. Pass when the TUI renders as in spike A, the line
arrives, and the toast shows on Windows 11. If the tray toast does not
show, use `windows-toasts` with an AppUserModelID registered by
`ccwork install`.

## 5. Phase 2: one terminal path (Linux)

Replace XEmbed with the spike A widget. ccwork stays Claude-only in this
phase. Daily-drive it on Linux for a week before phase 3, because the
terminal is the most used part of ccwork.

### 5.1 Module changes

| Module | Change |
|---|---|
| `src/ui/terminal_host.py` | Rewrite. A `QWebEngineView` that owns a `PtyBackend` and a `QWebChannel` bridge. It keeps its signals (`started`, `mapped` becomes "page ready", `finished`, `failed`, `zoom_requested`, `context_menu_requested`) and its methods (`start`, `stop`, `focus_child`, `is_running`, `paste_clipboard`, `type_text`, `send_suspend`, `apply_live_settings`). `type_text` and `paste_clipboard` write to the PTY. `send_suspend` writes `\x1a`. |
| `src/core/pty_backend.py` | New. `PtyBackend` with `spawn(argv, env, cwd, cols, rows)`, `write`, `resize`, `kill`, and a `data` / `exited` signal pair. One class for POSIX (`pty.fork`, a `QSocketNotifier` on the master fd) and one for Windows (`pywinpty`, a reader thread). The platform picks the class. There is no runtime fallback between them. |
| `src/ui/web/` | New. `terminal.html`, `terminal.js`, and the vendored xterm.js files with their license files. |
| `src/core/x11.py`, `src/core/xterm_osc.py` | Delete. |
| `src/core/key_grab.py` | Keep the binding table (`build_main_window_bindings`). Delete the X filter. The table drives `QShortcut`s for the sidebar and dialogs, and the JS key handler for the terminal. |
| `src/core/settings.py` | `XtermSettings` becomes `TerminalSettings`, and `to_xterm_args()` becomes `to_xterm_js_options()`. Theme, font, font size and scrollback apply live, so `apply_live` reports no knob that needs a respawn. Drop the `-xrm` and scrollbar knobs. |
| `src/main.py` | Delete the `WAYLAND_DISPLAY` → `xcb` block. |
| `src/core/terminal_session.py` | Builds the shell argv and env for `PtyBackend` in place of the `xterm` argv. |
| `src/ui/ctrl_z_warning.py` | Keep. The JS key handler triggers it. Linux only: Windows has no job control, so the setting and the dialog do not show there. |
| `src/ui/qt_theme.py` | Derive the palette from `TerminalSettings` colors. |
| `tests/live/` | Rewrite the harness. It drives the page through `runJavaScript` and the bridge, in place of `xdotool` and XTEST. Delete `probe_xgrabkey.py` and `check_focus_scoping.py`: Qt scopes the keys now. |

### 5.2 Docs

Rewrite the platform, `TerminalHost`, key binding and `x11.py` text in
`CLAUDE.md` and `README.md`. Delete `docs/roadmap-cross-platform.md`.

## 6. Phase 3: agent adapters (Linux)

### 6.1 Structure

`src/core/agents/` with `claude.py` and `copilot.py`. Each module defines
one `Agent` value:

| Field | Claude Code | Copilot CLI |
|---|---|---|
| `name` | `claude` | `copilot` |
| `binary` | `claude` | `copilot` |
| `normalize(event, payload)` | Identity | Maps event names and fields (section 6.2) |
| `resume_argv(session_id)` | `["claude", "--resume", id]` | `["copilot", f"--resume={id}"]` |
| `hook_install(sink_path)` | Entries in `~/.claude/settings.json`, with the `ccwork-hook-sink` marker | One file, `$COPILOT_HOME/hooks/ccwork.json` (default `~/.copilot/hooks/`) |
| `title_sync` | Two-way (`sessionTitle` output) | Off until spike B finds a title channel |
| `worktree_dir` | `.claude/worktrees/` | From spike B, or none |

The envelope gets an `agent` field:
`{"event", "agent", "row", "cwd", "ts", "payload"}`.
`MainWindow._on_hook_event` calls the row's adapter `normalize`, then
`RepoSidebar.apply_hook_event` as today. The event → state table in
`RepoListModel.apply_hook_event` does not change.

Rename the Claude-named symbols that mean "the agent":
`EVENT_CLAUDE_EXITED` → `EVENT_AGENT_EXITED` (event `AgentExited`),
`_CLAUDE_STATE_EVENTS` → `_AGENT_STATE_EVENTS`, the "Claude open" status
text → the agent name. Session recovery entries in `open_sessions.json`
get an `agent` field, and the Launch button uses `resume_argv`.

### 6.2 Copilot event map

Source: <https://docs.github.com/en/copilot/reference/hooks-reference>.
Spike B confirms each row.

| ccwork internal event | Copilot event | Note |
|---|---|---|
| `SessionStart` | `sessionStart` | Output `additionalContext` tells Copilot about `ccwork-rename`. |
| `UserPromptSubmit` | `userPromptSubmitted` | |
| `Stop` | `agentStop` (alias `Stop`) | The sink never returns `decision`. |
| `StopFailure` | `errorOccurred` | Error word from `error.name`. If `agentStop` follows in the same turn, the adapter drops it, so Done does not replace the error. |
| `PermissionRequest` | `permissionRequest` | The sink returns no `behavior`. |
| `Notification` | `notification` | `permission_prompt` and `elicitation_dialog` keep their badges. `agent_idle`, `agent_completed`, `shell_completed` and `shell_detached_completed` set no badge. |
| `SubagentStart` / `SubagentStop` | `subagentStart` / `subagentStop` | Keyed by `agent_id`. |
| `PreCompact` | `preCompact` | Copilot has no post-compact event. `Stop`, the next prompt and `SessionEnd` already clear the glyph. |
| `SessionEnd` | `sessionEnd` | |
| (none) | `preToolUse`, `postToolUse`, `postToolUseFailure`, `userPromptTransformed` | Not installed. Each tool call would start a process. |

No Copilot counterpart: the answer-clear notifications
(`elicitation_complete`, `elicitation_response`) and the usage-limit
notifications. Copilot rows clear the answer badge on the next prompt or
`Stop`, and never show the usage-limit badge.

### 6.3 `bin/` to Python

| Today | Becomes | Note |
|---|---|---|
| `bin/ccwork-hook-sink`, `bin/ccwork-lib.sh` | `ccwork-hook-sink` console script | Stdlib only. Sends the envelope to `$CCWORK_SOCK` (Unix socket on Linux, named pipe on Windows). Prints the title / `additionalContext` output. Always exits 0: the Copilot sources disagree on which exit codes deny a tool. No toast code. |
| `bin/claude` | `ccwork-run <agent> [args…]` | Runs the real binary as a child, keeps its exit code, sends `AgentExited`. The bash rcfile and the PowerShell init script define `claude` and `copilot` as functions that call it. `CCWORK_AGENT_DEPTH` stops nested runs from sending. |
| `bin/ccwork-rename` | `ccwork-rename` console script | Same options. |
| `install.sh`, `bootstrap.sh` | `ccwork install`, `ccwork uninstall` | Idempotent, `--dry-run`, backups under the ccwork data folder, writes the absolute sink path into each agent's hook config. |
| `bin/ccwork` | The `ccwork` GUI script from `pyproject.toml` | |
| `bin/ccwork-bashrc` | Stays (Linux rows) | Calls `ccwork-run`. |

### 6.4 Notifications

`src/core/notifier.py`, called from `MainWindow._on_hook_event` under
`ui.desktop_notifications`, with the message table that the sink has today.
Linux: `notify-send`, as the sink runs it today. Windows: the spike C
result.

## 7. Phase 4: Windows platform layer (VM)

| Area | Change |
|---|---|
| Paths | `src/core/paths.py`, one source for the config, data and runtime folders (`platformdirs`; `%APPDATA%\ccwork` for config on Windows). Every `~/.config/ccwork` and `$XDG_RUNTIME_DIR` use reads it. The terminal env carries `CCWORK_SOCK` and `CCWORK_TITLES`, so the sink computes no path. |
| Hook server | Windows name `ccwork-<user>` → `\\.\pipe\ccwork-<user>`, with `UserAccessOption`. A `QLockFile` in the runtime folder is the single-instance guard on both platforms, because a Windows pipe accepts two listeners on one name. The Linux socket probe goes. |
| PTY | `pywinpty` class of `PtyBackend`. Mind `iseof()` in 3.1.2: the read loop must end on EOF, not spin. |
| Row shell | `pwsh -NoLogo -NoExit -EncodedCommand <init>`. The init text comes from `src/shell/ccwork-init.ps1`. `-EncodedCommand` runs no script file, so execution policy does not block it. The init defines the `claude` / `copilot` functions, prints `CCWORK_NOTICE`, runs `CCWORK_SETUP_CMD`, and seeds `CCWORK_RESUME_CMD` with `[Microsoft.PowerShell.PSConsoleReadLine]::AddToHistory`. |
| Worktree setup | `setup_commands` returns a list of argv lists, as JSON in `CCWORK_SETUP_CMD`. Bash and PowerShell each run the list. The venv is `Scripts\` on Windows. |
| Badge picker | `EMOJI_PICKER_CANDIDATES` is empty on Windows. The badge field takes the Windows emoji panel (Win+.). |
| Ctrl+Z | Not shown on Windows (section 5.1). |
| Tests | The full `pytest` suite passes in the VM. Tests that need POSIX signals or a Unix socket carry a platform skip marker with the reason. |

## 8. Phase 5: the work laptop

Install by the path that gate 0 found. Daily-drive Copilot rows at work.
Log each defect as an issue with the Windows build and the Copilot CLI
version.

## 9. Risks

| Risk | Effect | Check |
|---|---|---|
| Claude Code or Copilot TUI flicker in xterm.js on ConPTY | Rows hard to read | Spikes A and C. The bundled `OpenConsole.exe` from `pywinpty` is newer than the system conhost. |
| Company policy blocks QtWebEngine, user-folder exes, or user hooks | No ccwork at work | Gate 0. |
| Copilot CLI changes hook names or payloads | Badges stop | The adapter is the one place to fix. The changelog shows hook changes in most weekly releases. |
| Copilot has no title channel | One-way titles on Copilot rows | Spike B, item 6. |
| Python sink start time on Windows (Defender scans each start) | Each hook delays the agent | Spike B, item 8. |

## 10. Sources

- Copilot hooks reference: <https://docs.github.com/en/copilot/reference/hooks-reference>
- Copilot CLI command reference: <https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference>
- Copilot CLI ACP server: <https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server>
- Copilot CLI README and changelog: <https://github.com/github/copilot-cli>
- Enterprise control of Copilot CLI: <https://docs.github.com/en/copilot/how-tos/copilot-cli/administer-copilot-cli-for-your-enterprise>
- ConPTY: <https://learn.microsoft.com/en-us/windows/console/createpseudoconsole>
- pywinpty: <https://github.com/andfoy/pywinpty>
- xterm.js: <https://github.com/xtermjs/xterm.js>
- QTBUG-81206 (web content takes shortcuts): <https://bugreports.qt.io/browse/QTBUG-81206>
- QLocalServer: <https://doc.qt.io/qt-6/qlocalserver.html>
- QSystemTrayIcon: <https://doc.qt.io/qt-6/qsystemtrayicon.html>
- PowerShell execution policies: <https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies>
- platformdirs on Windows: <https://platformdirs.readthedocs.io/en/stable/platforms.html>
