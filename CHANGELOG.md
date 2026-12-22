## Unreleased

- Releases publish only from GitHub Actions. Push `main` and the `v*` tag to `JonathanLee-LX/min`; do not upload from a local `npm publish`.
- Each tool call shows how long its body ran. While the body is still running, the web transcript, the TUI, and a TTY CLI line tick that call's own elapsed time. The clock starts when execution starts, so a permission prompt or a queued message is not included, and those ticks are not written into the session. The stored duration is the final body time, written once when the call ends (success, failure, or cancel). A sub-millisecond run is shown as `<1ms`, and a denial that never entered the tool is `0ms`. Older transcripts that have no duration field render unchanged.

## 0.1.0-alpha.14

`edit_file` for exact snippet edits, and skills as slash commands.

- `edit_file` replaces an exact snippet in an existing file, so a small edit does not resend the whole file. `write_file` remains for new files and full rewrites. The edit requires `read_file` of that path in the process (a successful `write_file` refreshes the snapshot) and does not write when the match is missing or ambiguous, the file changed on disk, or the write prompt is denied. `--ask-write` shows a short diff.
- Loaded skills are slash commands: type `/skill-name` (optional args) in CLI, TUI, or Web to load the skill and run it. Built-in commands still win on the same name.

## 0.1.0-alpha.13

User turns can attach images, PDFs, and text files.

- Bytes are stored as session blobs; messages keep `blobId`. Web has a paperclip / drag / paste tray; CLI takes repeatable `--file`; TUI and REPL use `/attach <path>`. OpenAI Chat Completions rejects PDFs; DeepSeek rejects both.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.12

Load Claude Code, Codex, and Cursor skills, MCP, and providers.

- min reads those agents' files below its own layers. A matching skill, MCP server, or named provider in `~/.min` or the project wins.
- Skill dirs include `~/.claude/skills`, `~/.codex/skills`, `~/.cursor/skills`, `~/.agents/skills`, and the same paths under the project, then `~/.min/skills` and `<cwd>/skills`.
- MCP comes from `~/.claude.json`, Codex `config.toml` `[mcp_servers]`, and Cursor `mcp.json`. HTTP `url` entries map to min's SSE remote servers.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.11

TUI loop polish and per-model context windows.

- Composer `Home` / `End` jump to line start/end (alongside `Ctrl+A` / `Ctrl+E`).
- `/model` can switch the model while a run is in progress.
- Tool and thinking blocks expand/collapse together. The status line is `Working... (duration)` while running and `Worked for …` after the turn.
- `runtime.modelContextTokens` and `providers.json` `maxContextTokens` set a context window per model. Switching models applies the cap without restarting.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.10

Web UI matches the terminal and fits a phone.

- The browser has the same slash commands as the TUI: `/resume`, `/model` (with a thinking-intensity step when the model accepts it), `/effort`, `/context`, `/compact`, `/name`, `/queue`, `/dense`, and the rest of the command list.
- Sessions, the model list, collapsed tool output and thinking, the permission prompt, and the footer (directory, git branch, model, context usage) are on the page.
- Wide windows keep the session list in a sidebar. Narrow windows use sheets. On a phone, Return inserts a newline and Send submits. Closed mermaid fences render as diagrams.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.9

Hybrid context folds oversized tool output, and the model can search it.

- Hybrid context projection folds oversized `tool_result`s even under the 256k default. Each folded original is written to `<cwd>/.min/sessions/<id>/outputs/<stash-id>.txt`, and the fold marker records `file=` plus indexed fact names (`key=NAME@offset`) without their values. The model chooses `recall_context` with `need` or `rg -n -C 2 -F` on that file. Session dispose deletes the spilled directory.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.8

TUI no longer flashes in web terminals.

- Stream and spinner paints enter the alternate screen and overwrite only changed rows. Fullscreen updates no longer emit `clearTerminal` (ED2), so the screen does not flash in web terminals that ignore DEC 2026.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.7

TUI slash pickers open on Enter and filter as you type.

- Enter on `/model` or `/resume` in the slash menu opens the list. Tab still completes with a trailing space so you can type an id.
- Session, model, and thinking-effort lists have a `filter` field. Typing narrows rows in place; column widths stay based on the full list.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.6

TUI model picker, thinking/tool colors, and `--version`.

- `/model` opens an ↑↓ list of catalog models and saved `providers.json` names. When the selected model accepts thinking intensity, Enter opens a second menu for `none` / `low` / `medium` / `high` / `max` / `default`. `/model <id>` still switches immediately.
- Thinking copy uses muted overlay; tool calls use sky and tool output uses subtext, so those side blocks no longer share the assistant foreground.
- `min --version` (`-v` / `-V`) prints `min <version> (node …)` and exits.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.5

TUI theme, spinner, and session polish.

- Config files follow a Command Code-style layout: `~/.min/` for preferences, credentials, providers, keybindings, and MCP; `<cwd>/.min/settings.json` (commit) and `settings.local.json` (gitignore) for project policy; `<cwd>/.mcp.json` for shared MCP servers. Field schemas and which of those files the CLI, TUI, and Web server apply are in `packages/config/README.md`.
- `~/.config/min/config.json` and `<cwd>/.min/config.json` are read only for compatibility. They do not change settings. The notice is recorded on the process notice log and shown through `client.notices` in the CLI, TUI, and Web UI.
- TUI notices use peach copy on a raised slate band that hugs the text, so the warning stands out from tool lines without filling the row.
- `/model` switches the model, or a saved `providers.json` entry, for the rest of the process. `/effort` sets thinking intensity (`none`, `low`, `medium`, `high`, `max`). `reasoningEffort` in config and `MIN_REASONING_EFFORT` set the starting value. DeepSeek responses still defaults to `high` when it is omitted.
- The slash-command list and the `/resume` list render above the composer. Opening or closing them no longer moves the input.
- A session name defaults to the first user message. `/name` asks the model for a short name, and `/name <text>` sets one. After Enter selects `/name`, the composer shows `设置会话名称或者AI总结` until a name is typed. The model request is not stored as a turn. `/resume` shows that name.
- Ctrl+T expands or collapses thinking. Ctrl+O still does that for tool output.
- The running line says `Thinking...`, `Tool calling...`, or `Working...`. A three-cell highlight walks off the word and re-enters from the left, on its own clock, like other Ink agent TUIs.
- Transcript spacing is 1 row between tool and thinking blocks, and 2 rows everywhere else.
- Default theme paints user input in brand mint (`mocha.lightGreen`) and leaves model output — assistant body, thinking, and tool copy — on the terminal foreground.
- Drag selects transcript text in the app, the same way Pi's fullscreen TUI does, and copies on release. The pointer is an I-beam over transcript text. Wheel ticks coalesce so scrolling does not hitch.
- `/resume` switches to a saved session. An exact id or a unique prefix matches. An unknown id is an error and does not create a session. The TUI list follows the selection past the first screen. Each row lines up the name, the latest prompt, the turn count, the local time, and a short id. The CLI session list uses the same columns. Slash-command hints share one column. Lists of records keep each field aligned.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.4

TUI composer, Markdown, and paint.

- `min` opens the TUI. One-shot prompts use `min -p`.
- Composer uses brand rules, soft-wraps, and a real caret for IME. Enter sends, Shift+Enter inserts a newline, and Esc aborts a running turn. After submit the caret returns to the start of the empty composer.
- `/resume` (formerly `/open`) lists sessions. `/context` shows the usage breakdown and `/version` prints the build. The meter under the composer shows cwd, model, and context percent. The default context window is 256k.
- Assistant Markdown, including tables, is parsed by `@min-agent/render` and painted in the TUI and Web UI.
- Stream and spinner paints overwrite rows in place instead of wiping the frame with `eraseLines`, so the screen does not flash while the model is working.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.3

Thinking stream + TUI flicker polish.

- TUI pauses spinner/stream paints while the terminal tab is unfocused (focus reporting), slowing background-tab flicker.
- Model reasoning streams as `thinking_delta` through core/client and shows as dim `think` lines in the TUI (OpenAI Responses summary + chat `reasoning_content`).
- DeepSeek Responses CoT uses `response.reasoning_text.delta` and `reasoning.effort` (summary is a no-op on DeepSeek).

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.2

TUI status and layout polish.

- Spinner status copy rotates by phase (pondering, composing, running `<tool>`, …) instead of staying on “thinking”.
- Default theme drops chat/composer block background fills; accents stay on the terminal background.
- Composer has no fill and reserves two terminal rows of height.
- Transcript growth no longer `setState`s during render, which had caused occasional screen flicker.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.1

TUI and release polish on top of the first alpha.

- TUI default theme uses a Catppuccin Mocha-inspired palette (green/blue accents, no block background fills).
- Tool output collapses to a one-line summary by default; **Ctrl+O** expands or collapses all tool results.
- Packed `@min-agent/min` sets `repository.url` for npm provenance on public GitHub publishes.
- Architecture/contract tests lock the dependency DAG, `RunEvent` / `ClientEvent` surfaces, session projection, and permission/config sidecars.

Install: `npm install -g @min-agent/min@alpha`

## 0.1.0-alpha.0

First alpha. npm publishes one package, `@min-agent/min`, with dist-tag `alpha`. The tarball is the full monorepo build (`min`, `min-tui`, `min-web`, and the workspace dists they use). Workspace packages stay private and are not published separately.

The harness contract for this alpha:

- `@min-agent/core` is the model round-trip and the tool loop.
- Permissions, skills, workspace tools, and the projected model view are composed before `createAgent`.
- CLI, TUI, and Web all go through `@min-agent/client`.
- Sessions can be mirrored to S3-compatible object storage (Cloudflare R2) with the `r2SyncExtension` session pack; local history stays canonical.

`[a]lways` writes a remembered pattern to `<cwd>/.min/permissions.json`. `--auto` keeps those grants in memory for the process only.

Known limits: `createRuntime` does not connect MCP servers. A remembered bash approval stores the command's first token, and shell compounds are stored exactly. The TUI has the REPL commands, scrollback, grapheme editing, phase spinners, Markdown assistant text, and mermaid diagrams. Chat turns and the composer use accent foregrounds without block fills; tool output nests under each call. Slash commands complete with Tab. Shared preferences go through `@min-agent/config` (user/project JSON, env, flags); TUI themes read `ui.theme` / `ui.themeOverrides`. Assistant text is painted per burst, so the screen follows the model instead of one token per layout. `apps/tui/src/render.ts` is the content API to extract into `@min-agent/render` when Web uses it. Web and some CLI startup flags are still thinner. There is no authentication.

Publishing is a GitHub Actions workflow. Push a `v<version>` tag that matches the root `package.json` version. The workflow builds the repo and publishes `@min-agent/min` only. The repository secret is `NPM_TOKEN` and must be an Automation token (or granular with 2FA bypass); a classic Publish token hits `EOTP` under account 2FA. A version already on npm is skipped, so the same tag can be re-run. Dist-tags are `alpha`, `beta`, `rc`, `next`, or `latest`.

Packed `@min-agent/min` includes `repository.url` so npm provenance can verify the GitHub Actions source.
