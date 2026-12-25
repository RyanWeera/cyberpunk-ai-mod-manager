# Code Map

A guide for an AI (or a person) that changes this code. Read this file first, then open only the file and lines you need.
The index at the end lists every module, class, function and constant with its line number (`L123`).
After you change code, run `python tools/code_map.py` so the line numbers stay right.

## The app in one paragraph
CP2077 AI Mod Manager is a Windows desktop app for Cyberpunk 2077 mods (version in `shared/store.py`, `VERSION`).
The user pastes Nexus or GitHub links (or picks files). The app downloads each mod, scans it with Microsoft Defender,
unpacks it into a staging folder and copies the enabled mods into the game folder. It watches the game, and after a
crash or a freeze it finds the cause and offers fixes. A small local AI (llama.cpp with a Qwen model) can pick fixes
and sort the load order. An MCP server lets other AI apps (Claude, Cursor) add and check mods through the window.

## Hard rules
1. Python 3.12+, standard library only. Do not add a pip package. The window is Tkinter.
2. Only `manager_ui/ui.py` may touch Tk. All other code runs without a window.
3. Worker threads never call the window. They call `notify(kind, payload)`; `App._drain` in `ui.py` reads the queue
   every 150 ms and updates the window. To show something new: add a `kind` in the controller and a branch in `_drain`.
4. Mod list order: `store.mods[0]` is the lowest priority. The last mod wins every conflict.
   Deploy writes `archive/pc/mod/modlist.txt` in reverse order, because the game loads the first archive first.
5. Always call Windows programs by full path (`SYS32`, `TAR` constants). Never use `shutil.which`.
   Never put a downloaded or user-chosen file name on a command line (tar reads from stdin; downloads get `ascii_name`).
6. Never print, log or commit the Nexus API key (`store.settings["api_key"]`) or `ipc.token`.
7. Free accounts: only `downloads/nexus_browser.py` clicks "Slow download" (hidden browser, Settings `auto_click`; owner decision 2026-11-20, Nexus's terms disallow it). Every failure must fall back to the manual click: the user clicks and Nexus sends an `nxm://` link.
8. Any link or text that comes from a web page or an AI app is untrusted. Video pages go through `finder.public()`.
   FOMOD paths go through `install._inside()`. Never blame a mod for files in shared game folders (`doctor.SHARED`).
9. Keep changes small. Follow the style around the code you change. Add or update a test in `tests/`.

## Commands
- Run from source: `python app.py`
- All tests: `python -m unittest discover -s tests -t .`
- One test file: `python -m unittest tests.test_install` (file names are in the index, section `tests/`)
- Lint: `uvx ruff check --select F,E9,B --ignore B023 .`
- Real crash check (Windows, about 1 minute): `python -u tests/e2e_crash.py`
- Refresh this map: `python tools/code_map.py`

## Folders
| Folder | Job | Entry point |
|---|---|---|
| `app.py` | Start-up: one window only, `nxm://` links from the browser, `--mcp` mode | `main` |
| `manager_ui/` | `ui.py` = the Tk window (pages, buttons). `controller.py` = all actions, no Tk | `ui.run`, `Controller` |
| `downloads/` | Link parsing, Nexus API (GraphQL + v1), GitHub releases, file download, framework list | `nexus.parse_link` |
| `installer/` | Unpack (tar.exe), FOMOD defaults, map files to game folders, deploy to the game | `install.install`, `deploy.deploy` |
| `crash_doctor/` | `watch.py` = game process, crash and freeze evidence. `doctor.py` = problems, fixes, load order | `doctor.diagnose` |
| `local_ai/` | Local model in llama-server: start, stop, ask for fixes and load-order rules | `llm.advise` |
| `ai_link/` | MCP server for AI apps; tool list and calls | `mcp.serve`, `tools.run` |
| `video_finder/` | Find mods a YouTube, TikTok or Instagram video shows, from its text | `finder.find` |
| `virus_scan/` | Microsoft Defender scan | `scan.scan` |
| `shared/` | Settings and mod list in one JSON file, game folder search | `Store`, `find_game` |
| `tests/` | unittest suite with fake game folders (`helpers.py`, `fake_game.py`) | - |
| `tools/` | Developer scripts (this map) | `code_map.py` |

## How the main flows run

### Add a mod (link -> installed)
1. `ui.App.add_links` -> `Controller.add_links` -> (background thread) `Controller._expand`, which calls
   `nexus.parse_link` for each line (`type`: nexus, github, url, file, collection; `file` only for a path that exists).
   A bad line is logged and skipped.
2. `Controller._add` expands collections and requirements, adds compatibility patches (`_compat`), sends frameworks
   to `add_framework`, and makes jobs with `_job` (state `queued`).
3. A worker thread (`Controller._worker`) takes the job and runs `Controller._run`:
   - Nexus without a premium key: try `nexus.github_copy`; else state `waiting` and the user clicks on Nexus.
     The `nxm://` link comes back through `app.py` -> pipe -> `ui.App._take` -> `Controller.handle_nxm`.
   - `fetch.download` into a new `job-*` folder -> `scan.scan` (if setting `virus_scan`) -> `Controller.install_job`.
4. `install_job` calls `install.install` (unpack, FOMOD, `layout`), writes the mod record into `store.mods`,
   then `_after_job` / `redeploy` calls `deploy.deploy` to copy enabled mods into the game folder.
Job states: `queued`, `running`, `waiting` (free-account click), `needkey`, `done`, `failed`.

### Game launch and crash
1. `watch.watch` (thread started in `Controller.__init__`) calls `Controller._game_started` and `_game_exited`.
2. `_game_exited` gets `watch.crash_evidence` (exit code, Windows events, REDEngine minidump, crash ID `fault`)
   or freeze evidence. After a crash it zips the logs (`doctor.keep_logs`) and adds the crash to
   `store.doctor["crashes"]`. It saves the exit in `store.doctor["last_exit"]`. Then:
   - A bisect is running (`store.doctor["bisect"]`): `_bisect_result(crashed, secs)` and stop.
   - No crash: save `last_good` (and `last_good_game`), add the mods that logged errors to `clean_errors`, and stop.
   - Crash or freeze: `doctor.diagnose` makes a list of problems, and `Controller.handle_problems` handles them.
3. `handle_problems` runs a fix without asking only when all are true: the game crashed, setting `auto_fix` is on,
   the problem has `auto=True`, severity `high`, and exactly one fix. The rest go to the window
   (`notify("problems")` -> `App.show_problems`). `Controller.apply(problem, fix)` runs a fix and logs it in
   `store.doctor["history"]`.
4. Bisect (find the bad mod by halves): `doctor.bisect_start`, `doctor.bisect_step`, `Controller.bisect_begin`.

### Problem and fix shapes (`crash_doctor/doctor.py`, `problem` and `fix`)
- A problem: `{"id", "title", "detail", "fixes", "severity", "auto"}`. Make one with `doctor.problem(...)`.
- A fix: `{"label", "action", "recommended"}`, `action` = `[verb, *args]`. Make one with `doctor.fix(...)`.
- Verbs handled in `Controller.apply`:
  - Can be undone (`Controller.undo`): `disable`, `enable`, `disable_many`, `order`, `prefer`, `ignore`.
  - Cannot be undone (they start work): `update` (`update_mod`), `install_fw` (`add_framework`), `queue_nexus`, `bisect_start`.
  A new verb needs a branch in `Controller.apply`; if it changes the mod list, also an `undo` value and a branch in `undo`.

### Local AI
`Controller.ask_ai` -> `llm.start` -> `Controller.check_now` (runs `doctor.diagnose` and `handle_problems`) ->
`llm.advise` (JSON schema answers: `SCHEMA`, `REPORT_SCHEMA`, `order_schema`) -> `notify("ai")` -> `App.show_ai`
-> `Controller.apply_ai`. The engine stops while the game runs (`llm.block`).
Load-order rules from the AI go into `doctor.best_order(store, after)`.

### Window events (`notify(kind, payload)` -> `App._drain`)
`job` (one download row), `mods` (mod list changed), `log`, `key` (API key check), `game` (running or not),
`problems`, `video`, `browse`, `thumbs`, `ai_status`, `ai`, `pack_choice`, `outdated`, `show`, `confirm` (an nxm link
nobody asked for: the user must say yes).

### Threads and locks
Three download workers, one game-watch thread, and `Controller.bg(fn)` for one-off work. `Controller.lock` guards
the job list; `store.lock` (re-entrant) guards all store data. Code inside `apply` takes `store.lock` again, so keep it an `RLock`.

### AI apps (MCP)
`app.py --mcp` -> `mcp.serve` reads JSON-RPC on stdin -> `app.ask_window` sends the call over the owner-only pipe
-> `ui.App._take` -> `tools.run` -> calls the controller. Tool list: `ai_link/tools.py`, `TOOLS`.

## Saved data (`shared/store.py`, file `state.json` in the data folder)
- Data folder: `%LOCALAPPDATA%\CP2077ModManager`, or the `CP2077MM_DATA` environment variable. Subfolders: `downloads`, `mods` (staging), `backups`.
- `settings`: `game_dir`, `api_key`, `virus_scan`, `auto_fix`, `include_optional`, `theme` (defaults: `DEFAULTS`).
- `mods`: list of records: `id`, `name`, `version`, `enabled`, `source`, `files` (game-relative paths), `needs`
  (framework names), `requires`, `framework`, `installed`. Mod ids (`Controller.install_job`): `nexus-<mod>-<file>`,
  `gh-<owner>-<repo>`, `url-<name>`, `file-<name>`. An update (`replace`) keeps the old id.
- `deployed`: lowercase game path -> mod id (None = copy again). `deploy_game`: the game folder it describes.
  `modlist_tracked`: whether deploy owns `modlist.txt`.
- `doctor`: `last_launch`, `last_exit`, `last_good`, `last_good_game`, `bisect`, `history`, `ignored`,
  `crashes` (last 50: time, crash ID, seconds), `clean_errors` (mods that logged errors in the last 3 clean launches).
- Crash log zips: `crash_logs/` in the data folder (newest 10).
- `packs`: pack name -> `[[mod id, on], ...]`; `pack`: current pack; `pack_info`: Nexus pack links and names.
- Change data only under `store.lock`, then call `store.save()`.

## Where to change things
| Task | File and symbol | Test file |
|---|---|---|
| New link type or Nexus query | `downloads/nexus.py` (`parse_link`, `gql`), then `Controller._add` | `tests/test_links.py` |
| New core framework (from GitHub) | `downloads/fetch.py` (`FRAMEWORKS`) and `controller.CORE` | `tests/test_links.py` |
| Where a kind of mod file installs | `installer/install.py` (`layout`, `ROOTS`, `needs_for`) | `tests/test_install.py` |
| How files reach the game folder | `installer/deploy.py` (`deploy`, `load_order`) | `tests/test_deploy.py` |
| New crash rule | `crash_doctor/doctor.py` (add a check, call it in `diagnose`) | `tests/test_doctor.py` |
| New fix type | `doctor.fix(...)` in the rule + a branch in `Controller.apply` and `undo` | `tests/test_controller.py` |
| Crash or freeze detection | `crash_doctor/watch.py` (`watch`, `crash_evidence`, `read_dump`) | `tests/test_doctor.py`, `tests/e2e_crash.py` |
| Auto-sort order | `doctor.best_order`, `Controller.auto_sort` | `tests/test_doctor.py` |
| Mod packs | `Controller.save_pack`, `use_pack`, `merge_packs`, `complete_pack`; window: `App._tab_my`, `_pack_card` | `tests/test_controller.py` |
| App self-update (Settings > Update) | `fetch.app_latest`, `Controller.update_app`, `controller.SWAP`; window: `App.update_app` | `tests/test_controller.py`, `tests/test_links.py` |
| New setting | `shared/store.py` (`DEFAULTS`) + `App._tab_settings`, `save_settings`, `refresh_settings` | `tests/test_ui.py` |
| New page or button in the window | `manager_ui/ui.py` (`App._tab_*`, `_buttons`), action in `controller.py` | `tests/test_ui.py` |
| Colours and themes | `ui.THEMES`, `App._style`, `App._recolor` | `tests/test_ui.py` |
| What the local AI is asked or how its answer is checked | `local_ai/llm.py` (`RULES`, `SCHEMA`, `advise`) | `tests/test_ai.py`, `tests/ai_bench.py` |
| New tool for AI apps | `ai_link/tools.py` (`TOOLS` + a function, then `run`) | `tests/test_ai.py` |
| Video sites, mods found in a video | `video_finder/finder.py` (`video_text`, `links`, `find`) | `tests/test_video.py` |
| Virus scan | `virus_scan/scan.py` | `tests/test_virus_scan.py` |
| Start-up, `nxm://` links, single window | `app.py` (`main`, `register_nxm`, `HandOver`) | `tests/test_app.py` |

## Files that are not code
- `CP2077 AI Mod Manager.exe`: build output. Never edit it; rebuild it (see `AGENTS.md` and `_meta/rules.md`).
- `local_ai/MODEL.md`: model license notes. `local_ai/model/` and `local_ai/engine/` are downloaded, not in git.
- `.github/workflows/tests.yml`: runs all tests on Windows for each push and pull request.

## Index (generated, do not edit by hand)
<!-- BEGIN GENERATED: python tools/code_map.py -->
### `ai_link/mcp.py` (48 lines)
MCP server on stdin/stdout, so AI apps (Claude Desktop, Claude Code, Cursor and others) can use the mod manager.
Uses: ai_link/tools.py
Used by: app.py

- L10 def `reply`: The answer to one JSON-RPC message, or None for a notification.
- L34 def `serve`: call(tool name, arguments) -> text.

### `ai_link/tools.py` (131 lines)
The tools that AI apps (Claude Desktop, Claude Code, Cursor and other MCP apps) can call.
Uses: downloads/fetch.py, downloads/nexus.py, video_finder/finder.py
Used by: ai_link/mcp.py, manager_ui/ui.py

- L11 `TOOLS` (constant)
- L35 def `add_mods`
- L72 def `find_mods_in_video`
- L81 def `status`
- L101 def `sort_load_order`
- L105 def `check_problems`
- L113 def `run`: One call from the MCP server process, JSON {"tool", "args"} -> {"text"} or {"error"}.
- L125 def `private`: The home folder holds the Windows user name: the AI app (often an online service) sees it as ~.

### `app.py` (194 lines)
Cyberpunk 2077 AI Mod Manager.
Uses: ai_link/mcp.py, manager_ui/ui.py, shared/store.py

- L27 `PIPE` (constant)
- L28 `TOKEN` (constant)
- L29 `NXM_KEY` (constant)
- L32 def `nxm_command`
- L40 def `register_nxm`: Make Windows open nxm:// links with this app (current user only, no admin).
- L50 def `nxm_owner`: The name of the program Windows now gives nxm:// links to (such as "Vortex"), or "" when none is set.
- L62 def `nxm_registered`
- L71 class `_SA`
- L75 class `_OwnerOnlyPipe`: PipeListener whose pipe only its owner (the account that started the window) can open.
  - L79 `.__init__`
  - L87 `._new_handle`
- L97 class `OwnerListener`: Listener(address, family="AF_PIPE") on an owner-only pipe.
  - L100 `.__init__`
- L104 class `HandOver`: One attempt to give msg to the running window, on a helper thread so that a pipe holder that never answers cannot block start-up.
  - L108 `.__init__`
  - L113 `.run`
- L122 def `ask_window`: Run one AI-app tool in the window and return its text.
- L153 def `main`

### `crash_doctor/doctor.py` (659 lines)
Find why the game crashed (or will), and list every way to fix each problem.
Uses: downloads/fetch.py
Used by: manager_ui/controller.py

- L22 `LEVEL_OK` (constant)
- L23 `ERR` (constant)
- L24 `PATH` (constant)
- L25 `ARCH` (constant)
- L26 `ACR` (constant)
- L27 `ACR_NEXUS` (constant)
- L28 `CODES` (constant)
- L38 `HAND` (constant)
- L40 `STAMP` (constant)
- L41 `SLOW` (constant)
- L42 `LOGS` (constant)
- L44 `SHARED` (constant)
- L50 def `problem`
- L54 def `fix`
- L58 def `owner_index`: (files, dirs): lowercase game path -> mod id.
- L82 def `owner_of`
- L100 def `owners_in`
- L108 def `log_errors`: {mod id: {"lines": [...], "strong": bool}} from framework logs written since `since`.
- L141 def `mod_fixes`
- L148 def `missing_frameworks`
- L163 def `missing_requirements`
- L176 def `archive_hashes`: Resource hashes inside a .archive (RDAR v12: 40-byte header, index of 56-byte file entries).
- L191 def `overlaps`: (sizes, pairs): how many archive resources and loose game files each enabled mod changes, and how many of them each pair of mods (lower, higher in ...
- L204 def `archive_conflicts`
- L222 def `changed_since_good`
- L234 def `best_order`: Every mod id in the load order most likely to work (index 0 = lowest priority).
- L282 def `moved`: How many mods the order `new` moves compared with `old`: all but the most that keep their order.
- L292 def `acr_report`: (path, text) of the newest Advanced Crash Reporter report written since `since`, or None.
- L312 def `call_path`: Mods whose code is on the stack of the crashing thread (or of the main thread in a freeze).
- L333 def `freeze_problems`: Problems from the snapshot of a game that stopped responding and never came back.
- L350 def `hand_installed`: [(game path, modified time)] of mods in the game folder that this app did not install, newest first.
- L376 def `recent_hand_installed`
- L389 def `game_version`: File version of the game's exe, e.g.
- L404 def `game_updated`: A problem when the game changed since the last launch that worked: frameworks often break after a patch.
- L421 def `slow_mods`: {mod id: seconds} for DLL mods that took longer than `limit` to load, from RED4ext's log: the time from the line that loads the mod to the next line.
- L442 `AI_ASK` (constant)
- L446 def `report`: Plain-text report to share with a mod author, or (for_ai) to paste into an AI chat.
- L485 def `diagnose`: All problems, worst first.
- L553 def `crash_notes`: The crash ID and how often it happened, and where the crash logs were saved.
- L565 def `noisy_mods`: Ids of mods that logged errors in a launch that ended without a crash.
- L571 def `keep_logs`: Zip this crash's REDEngine report and the mod logs written since `since` into the data folder, because the game deletes old logs.
- L604 def `requires_pairs`: (required mod id, mod id that needs it) from the Nexus requirements of `mods`.
- L613 def `bisect_start`: Suspects come after the mods they require, so every first half (`testing`) holds what its mods need.
- L635 def `bisect_off`: Mods to turn off for this launch: the suspects not tested, and every mod that needs one of them, so the game can still start.
- L644 def `bisect_step`: Next state after one launch.

### `crash_doctor/watch.py` (283 lines)
Watch for the game process, and after it exits collect crash evidence: its exit code, Windows crash events, and REDEngine crash reports (whose mini...
Used by: manager_ui/controller.py

- L14 `EXE` (constant)
- L15 `NO_WINDOW` (constant)
- L16 `SYS32` (constant)
- L18 `WAIT_TIMEOUT` (constant)
- L19 `HANG_AFTER` (constant)
- L23 class `SymbolInfo`
- L30 def `kernel32`
- L39 def `hung`: True when a visible window of process `pid` is "Not responding".
- L57 def `write_dump`: Snapshot (threads, their stacks, modules) of running process `pid` as a minidump in `folder`: its path, or None.
- L84 def `find_pid`
- L94 def `watch`: Call on_start(t) when the game starts and on_exit(t_started, exit_code, freeze) when it stops, until stop is set.
- L138 def `parse_events`: [(faulting module path or '' for hangs, process start as unix time or None, fault offset or None)] for game crash events in `wevtutil /f:text` output.
- L152 def `symbol`: Function name at `addr` from the .pdb file next to a module, or None.
- L180 def `read_dump`: From a minidump (.dmp): module: path of the module the crash happened in (None for a freeze snapshot, which has no crash) code: exception code stac...
- L240 def `dump_module`: Path of the module the crash happened in, read from a minidump (.dmp), or None.
- L245 def `fault_id`: Short crash ID, the same for every crash at the same instruction: 'Bad.dll+0x10'.
- L250 def `_mtime`
- L257 def `crash_evidence`: `since` is when polling saw the game start (up to one poll late); events of older game processes are ignored.

### `downloads/fetch.py` (145 lines)
HTTP helpers, file downloads with progress, and GitHub releases for the core frameworks.
Uses: shared/store.py
Used by: ai_link/tools.py, crash_doctor/doctor.py, downloads/nexus.py, local_ai/llm.py, manager_ui/controller.py, manager_ui/ui.py

- L16 `SYS32` (constant)
- L18 `UA` (constant)
- L21 `FRAMEWORKS` (constant)
- L31 `FW_BY_NEXUS` (constant)
- L32 `FW_BY_REPO` (constant)
- L35 def `http_json`
- L42 def `github_latest`
- L51 `APP_REPO` (constant)
- L54 def `app_latest`: {"tag", "url"} of the exe in this app's newest GitHub release, or None when this version is the newest.
- L68 def `ascii_name`: A plain ASCII file name.
- L76 `SHRINK` (constant)
- L94 def `thumbnails`: {url: png path} of w x h crops of Nexus images, cached in folder.
- L123 def `download`: Download url into folder.

### `downloads/nexus.py` (259 lines)
Nexus Mods: link parsing, mod and collection lookups (GraphQL, no key needed) and download links (v1 REST).
Uses: downloads/fetch.py
Used by: ai_link/tools.py, downloads/nexus_browser.py, manager_ui/controller.py, manager_ui/ui.py, video_finder/finder.py

- L15 `GQL` (constant)
- L16 `API` (constant)
- L17 `GONE` (constant)
- L18 `GAME_2_0` (constant)
- L19 `OUTDATED` (constant)
- L23 def `outdated`: Why a mod may not work with the game any more, or "" when nothing says so.
- L34 def `gql`
- L41 def `mod_info`
- L54 def `pick_file`: The asked-for file, else the newest primary MAIN file, else the newest file still listed.
- L62 def `newer_file`: A newer upload that replaces file_id (same file name first), or None when file_id is current.
- L72 def `collection`
- L85 def `mod_names`: {mod id: {"name", "endorsements"}} for Cyberpunk mods, in one request.
- L93 def `mods_requiring`: [{"mod_id", "name"}] of the Cyberpunk mods that list mod_id as a requirement (patches and add-ons for it).
- L107 def `github_copy`: {"repo", "url"} of the author's own GitHub release of a Nexus mod, so a free account needs no click; else None.
- L134 def `collection_info`: {"name", "endorsements"} of a Cyberpunk collection, without its file list.
- L140 def `search`: Cyberpunk mods with any of `words` in their name, best first.
- L157 `SORTS` (constant)
- L161 def `browse`: One page of Cyberpunk mods for the Browse tab: {"total", "categories": {name: count}, "mods": [...]}.
- L183 def `browse_packs`: One page of Cyberpunk collections (mod packs), in the same shape as browse().
- L207 def `validate`
- L211 def `download_url`
- L217 def `files_page`: The page where a free user clicks "Slow download"; Nexus then hands the nxm:// link to this app.
- L222 def `parse_link`: One pasted line -> a job description dict, None for blank/comment lines, ValueError when unknown.

### `downloads/nexus_browser.py` (421 lines)
Hidden browser that clicks "Slow download" on Nexus for free accounts (owner decision 2026-11-20, Settings > "Click 'Slow download' for me").
Uses: downloads/nexus.py
Used by: manager_ui/controller.py, manager_ui/ui.py

- L27 `BRAVE` (constant)
- L28 `BROWSERS` (constant)
- L32 `FLAGS` (constant)
- L34 `GUID` (constant)
- L35 `LOGIN_JS` (constant)
- L36 `HOOK_JS` (constant)
- L41 `CLICK_JS` (constant)
- L44 `POLL_JS` (constant)
- L45 `READY_JS` (constant)
- L46 `GAP` (constant)
- L49 class `NeedLogin`: The Nexus page shows a login link, so the hidden click cannot work until the user logs in once.
- L53 def `find_browser`: Path of Brave, Edge or Chrome (the first one installed, in that order), or "" when none is.
- L62 def `scan_nxm`: The first string in a JSON value that starts with nxm:// (DevTools events nest it anywhere), or "".
- L73 def `ws_frame`: One masked client WebSocket frame (RFC 6455: clients must mask).
- L85 def `ws_message`: ((opcode, fin, payload), rest) of one complete frame in buf, (None, buf) while it is incomplete.
- L113 class `WS`: A small WebSocket client for the DevTools protocol: text both ways, pings answered.
  - L116 `.__init__`
  - L137 `.send`
  - L140 `.recv`: One text message, or None when nothing arrived in `timeout` seconds.
  - L171 `.close`
- L179 class `Tab`: One page in the browser: DevTools calls and the events they produce.
  - L182 `.__init__`
  - L187 `.call`: Send one DevTools command and return its result; a protocol error raises RuntimeError.
  - L204 `.pump`
  - L209 `.run`: Evaluate js and return its value (returned by value, so JSON-safe results only).
  - L216 `.wait_ready`
  - L227 `.wait_nxm`: The nxm:// link the site answers the click with, from any DevTools event or the page hook, or None.
- L246 class `Browser`: One browser process on its own profile folder.
  - L249 `.__init__`
  - L256 `.alive`
  - L259 `.start`
  - L278 `._http`
  - L282 `.open`: A new Tab loading `url` (PUT /json/new; older builds only take GET).
  - L294 `.pages`
  - L297 `.wait_login`: True when an open page no longer shows a login link.
  - L315 `.close`
  - L322 `.quit`
- L333 class `Clicker`: The Nexus click queue's hidden browser.
  - L338 `.__init__`
  - L346 `._hidden`
  - L354 `.click`: Run on a worker thread: click for one waiting job.
  - L365 `._click`
  - L381 `._try`: Open the file's page hidden, click, and return the nxm:// link.
  - L398 `._login`: One visible window on the same profile so the user can log in once; the login is kept.
  - L416 `.close`

### `installer/deploy.py` (114 lines)
Copy enabled mods from staging into the game folder.
Uses: shared/store.py
Used by: manager_ui/controller.py

- L10 `ARCHIVES` (constant)
- L12 `KEEP` (constant)
- L16 def `plan`
- L25 def `_remove`
- L38 def `_switch_game`: The game folder changed since the last deploy: take the mods out of the old folder first.
- L53 def `load_order`: (managed, others): archive file names in load order.
- L66 def `deploy`: Sync the game folder with the enabled mods.

### `installer/install.py` (213 lines)
Turn a downloaded archive into game-relative files: unpack, run a FOMOD installer with its default choices, and put loose files in the folder the g...
Used by: manager_ui/controller.py

- L13 `TAR` (constant)
- L14 `NO_WINDOW` (constant)
- L15 `ROOTS` (constant)
- L16 `CET_MODS` (constant)
- L19 def `extract`: Unpack `archive` into the new folder `dest` with tar.exe.
- L39 def `safe`
- L43 def `_inside`: A relative path that stays inside its folder.
- L50 def `fomod_tree`: If the mod has a FOMOD installer, copy the default choices into `out` and return it, else None.
- L115 def `layout`: [(source file, game-relative posix path)] for everything the game can use in `tree`.
- L168 def `needs_for`: Framework names the files need, from where they install and what kind they are.
- L187 def `install`: Unpack `archive` into the staging folder `stage` in game layout.

### `local_ai/llm.py` (211 lines)
The local AI: an open model (Qwen3.5, Apache 2.0 license) that runs on this PC in llama.cpp's llama-server (MIT license).
Uses: downloads/fetch.py, shared/store.py
Used by: manager_ui/controller.py, manager_ui/ui.py

- L23 `HOME` (constant)
- L24 `ENGINE` (constant)
- L26 `MODEL` (constant)
- L29 `SERVER` (constant)
- L30 `MODEL_FILE` (constant)
- L33 `BLOCKED` (constant)
- L34 `RULES` (constant)
- L42 `SCHEMA` (constant)
- L46 `REPORT` (constant)
- L51 `ACTIONS` (constant)
- L52 `REPORT_SCHEMA` (constant)
- L56 `ORDER` (constant)
- L62 def `order_schema`: Asks about each of the n mods by number: small models leave a free list of pairs empty, but fill one slot per mod.
- L69 def `ready`
- L73 def `fetch`: For a run from source (the release zip has both files): download the engine and the model and check their hashes.
- L89 def `checked`
- L100 def `running`
- L104 def `block`: on: the game starts or the window closes.
- L113 def `start`: Start the engine with the model, on a free local port, and wait until the model is loaded.
- L151 def `stop`: Give the PC back (the game starts, or the window closes): end the engine, which frees the model's memory.
- L161 def `chat`
- L173 def `advise`: {"summary", "fixes": [(problem, fix, why)], "after": [(lo id, hi id)]}: hi must load after (win over) lo.

### `manager_ui/controller.py` (917 lines)
Everything the window does, without Tk: links -> jobs -> download -> virus scan -> install -> deploy, plus game launch, crash handling, fixes and u...
Uses: crash_doctor/doctor.py, crash_doctor/watch.py, downloads/fetch.py, downloads/nexus.py, downloads/nexus_browser.py, installer/deploy.py, installer/install.py, local_ai/llm.py, shared/store.py, video_finder/finder.py, virus_scan/scan.py
Used by: manager_ui/ui.py

- L29 `SWAP` (constant)
- L34 `COMPAT` (constant)
- L35 `NOT_COMPAT` (constant)
- L36 `CORE` (constant)
- L37 `GAME_ON` (constant)
- L40 class `Controller`
  - L41 `.__init__`
  - L63 `.key`
  - L66 `.bg`
  - L74 `.check_key`
  - L94 `.add_links`
  - L97 `.add_link`: One link that is parsed already, such as the nxm link the user said yes to.
  - L101 `._expand`
  - L110 `._have`
  - L114 `._job`
  - L122 `._set`
  - L126 `._add`
  - L180 `._compat`: Add the compatibility patches for mod_id and the user's other mods.
  - L209 `.add_framework`
  - L220 `.handle_nxm`: An nxm:// link from the browser.
  - L250 `._next_click`: Free accounts: the next waiting file, one at a time.
  - L265 `._manual_click`: The hidden browser could not click (no login, Nexus changed its page, ...): back to the manual way.
  - L277 `.reopen`
  - L280 `.skip`: Only a download that has not started can be skipped.
  - L292 `.retry`
  - L301 `._worker`
  - L323 `._run`
  - L382 `.install_job`
  - L413 `._after_job`
  - L422 `.redeploy`
  - L433 `._try`
  - L439 `.set_enabled`
  - L447 `.move`
  - L457 `.save_pack`: Keep the mod list as it is now (which mods are on, and their order) as the mod pack `name`.
  - L468 `.use_pack`: Turn on the pack's mods in the pack's order and turn off the rest.
  - L485 `.complete_pack`: Download the pack's Nexus mods that are not installed yet.
  - L517 `._finish_pack`: After Complete installation: once none of the downloads is left (done, failed or skipped), use the pack: its mods on, in its order, the rest off.
  - L530 `.update_app`: Get this app's newest version from GitHub.
  - L564 `.merge_packs`: One pack with every mod of `names`.
  - L583 `.delete_pack`
  - L592 `.remove`
  - L599 `.update_mod`
  - L614 `.has_update`
  - L626 `.launch`: Start the game with the mods that are on, or first set the mod list to the mod pack `pack`.
  - L658 `._game_started`
  - L669 `._game_exited`
  - L705 `.crash_report`: Text of a report about the last game exit and the current mods, to share with a mod author or an AI chat.
  - L710 `.check_now`
  - L716 `.handle_problems`
  - L726 `.apply`
  - L761 `.undo`
  - L781 `._order`: Sort the mod list by `ids`; a mod not in `ids` (added since) goes last, in its old order.
  - L786 `.auto_sort`: Put the mods in the best load order (the Crash doctor can undo it), then check them for problems.
  - L799 `.setup_ai`: Download the engine and the model when they are missing (a run from source), then start the engine once.
  - L813 `.ask_ai`: Check the mods, let the local AI pick fixes and load-order rules, and send the advice to the window.
  - L845 `.apply_ai`: The order first, so that a fix that moves one mod (prefer) keeps the last word.
  - L854 `.find_in_video`
  - L862 `.bisect_begin`
  - L872 `._bisect_apply`
  - L883 `.bisect_cancel`
  - L890 `._bisect_result`

### `manager_ui/ui.py` (1985 lines)
The window.
Uses: ai_link/tools.py, downloads/fetch.py, downloads/nexus.py, downloads/nexus_browser.py, local_ai/llm.py, manager_ui/controller.py, shared/store.py
Used by: app.py

- L23 `THEMES` (constant)
- L31 `BG, PANEL, PANEL2, FG, DIM, ACCENT, HOT, INK, HOVER, SEL, BANNER` (constant)
- L34 def `use_theme`
- L40 `KEY_PAGE` (constant)
- L41 `EXAMPLES` (constant)
- L44 `LEVEL` (constant)
- L45 `ACTIVE` (constant)
- L46 `CURRENT` (constant)
- L47 `ICONS` (constant)
- L49 `RAIL` (constant)
- L53 class `Tip`: Help text that shows while the mouse is over a widget.
  - L56 `.__init__`
  - L62 `.show`
  - L70 `.hide`
- L76 def `paint`: Draw shape(x, y) -> colour or None into img, smoothed with 3x3 samples per pixel.
- L97 def `pill`: True inside a w x h stadium (a rectangle with round ends).
- L103 def `switch`: A toggle switch picture for the mod list: an accent pill with the knob right when on, a grey one when off.
- L112 def `mark`: A check box ("check") or option button ("radio") picture in the theme colours.
- L139 def `short`: 20381596 -> '20.4M', like a store page.
- L147 def `ago`: '2026-11-17T10:00:00Z' -> '3 days ago'.
- L160 class `App`
  - L161 `.__init__`
  - L215 `.px`
  - L219 `._style`
  - L318 `._buttons`: spec: (label, command, tooltip).
  - L328 `._tree`
  - L343 `._text`
  - L347 `._header`
  - L374 `._rail`: The page bar on the left, like a launcher: an icon per page, its name shows on hover.
  - L389 `._page_changed`
  - L396 `._statusbar`
  - L405 `._scroller`: (outer frame, canvas, inner frame): a frame that scrolls with the mouse wheel.
  - L420 `._wheel`
  - L427 `._tab_browse`
  - L482 `._browse_shown`
  - L486 `._browse_kind`: Mods <-> Mod packs: each has its own categories, so the list is built again on the next load.
  - L494 `._browse_soon`: Search while the user types, once they pause.
  - L500 `.browse`
  - L517 `.show_browse`
  - L555 `._browse_card`
  - L611 `.show_thumbs`
  - L623 `._browse_marks`: Install buttons say 'Installed' for mods that are in the mod list.
  - L634 `.browse_install`
  - L647 `._tab_mods`
  - L735 `._tab_my`: My mod packs: the Nexus packs the user installed and the packs they saved or merged, as cards.
  - L760 `.find_packs`
  - L766 `.refresh_pack_page`
  - L778 `._pack_card`
  - L821 `.launch_pack`
  - L826 `._search_box`: A search field with a magnifier and a grey hint while it is empty.
  - L840 `._pack_head`
  - L848 `._tab_add`
  - L879 `._tab_find`
  - L902 `._tab_downloads`
  - L922 `._tab_crash`
  - L967 `._tab_ai`
  - L1008 `._tab_settings`
  - L1070 `.update_app`
  - L1075 `.show_update`
  - L1087 `._selected`
  - L1090 `._safe`
  - L1096 `.say`
  - L1099 `.select_all`
  - L1103 `.close`: No new copy starts.
  - L1118 `._close_when_free`
  - L1126 `.redeploy`
  - L1134 `.launch`
  - L1147 `.picked_pack`
  - L1151 `.refresh_packs`
  - L1157 `.save_pack`
  - L1170 `.use_pack`
  - L1177 `.complete_pack`
  - L1185 `.delete_pack`
  - L1191 `.merge_packs`
  - L1225 `._mods_hover`: Light up the row under the mouse.
  - L1236 `._mods_click`: The switch turns a mod on or off; the Actions cell holds update, remove and more.
  - L1252 `.add_dialog`: Ways to add mods, as a list to pick from.
  - L1295 `.pack_choice`: A mod pack with optional mods, or with mods that may not work with the game any more: the user picks what to download.
  - L1337 `.ask_outdated`: A mod that may not work with the game any more: Download it anyway, or Skip it.
  - L1358 `._hot`
  - L1362 `._mods_menu`
  - L1369 `._set_on`
  - L1373 `.toggle`
  - L1379 `.move`
  - L1385 `.auto_sort`
  - L1389 `.update`
  - L1395 `.remove`
  - L1405 `.open_folder`
  - L1410 `.install_core`
  - L1416 `._placeholder`
  - L1424 `._links_text`
  - L1427 `._count_links`
  - L1431 `.paste`
  - L1440 `.add_links`
  - L1451 `.add_files`
  - L1459 `.find_video`
  - L1466 `.show_found`
  - L1479 `.add_found`
  - L1487 `.open_found`
  - L1491 `.setup_ai`
  - L1499 `.ask_ai`
  - L1503 `.ask_bug`
  - L1510 `.show_ai`
  - L1529 `.copy_setup`: The MCP setup that starts this app as `--mcp` (the exe, or python with app.py when run from source).
  - L1539 `._job_do`
  - L1549 `.retry_failed`
  - L1557 `.clear_jobs`
  - L1565 `.show_problem`
  - L1586 `.apply_fix`
  - L1601 `.undo`
  - L1608 `.save_report`
  - L1619 `.copy_report`
  - L1624 `.open_crash_logs`
  - L1630 `.bisect_begin`
  - L1636 `.bisect_cancel`
  - L1640 `.browse_game`
  - L1646 `.detect_game`
  - L1654 `.save_settings`
  - L1666 `.set_theme`
  - L1676 `._recolor`: Plain Tk widgets keep the colours they were made with; ttk ones follow _style.
  - L1694 `.check_key`
  - L1702 `.register_nxm`
  - L1712 `.hide_banner`
  - L1717 `.refresh_settings`
  - L1732 `.refresh_setup`
  - L1741 `.refresh_mods`
  - L1774 `.show_job`
  - L1784 `.refresh_progress`
  - L1821 `.refresh_tabs`
  - L1833 `.refresh_history`
  - L1839 `.refresh_bisect`
  - L1848 `.show_problems`
  - L1868 `.log_line`
  - L1875 `._drain`
  - L1924 `._serve`: Second app instances (started by nxm:// links) connect to the named pipe here.
  - L1936 `._take`: Both sides prove they know the token; only then is the nxm link (or "show") read.
- L1976 def `run`

### `shared/store.py` (100 lines)
App data folder, settings and the installed-mod list, kept in one JSON file.
Used by: app.py, downloads/fetch.py, installer/deploy.py, local_ai/llm.py, manager_ui/controller.py, manager_ui/ui.py

- L9 `VERSION` (constant)
- L10 `DATA` (constant)
- L11 `GAME_EXE` (constant)
- L12 `DEFAULTS` (constant)
- L16 def `kind_of`: A mod's file types for people: "Framework", or e.g.
- L30 class `Store`: mods[0] is the lowest priority; the last mod in the list wins every conflict.
  - L33 `.__init__`
  - L52 `.save`
  - L61 `.mod`
  - L64 `.enabled`
  - L67 `.game`
- L72 def `find_game`: Look in Steam libraries, GOG and Epic for the Cyberpunk 2077 folder.

### `tests/ai_bench.py` (130 lines)
Bug-chat benchmark with the real local AI: `py -u tests/ai_bench.py practice|hidden [model.gguf]`.
Uses: local_ai/llm.py, manager_ui/controller.py, shared/store.py, tests/helpers.py

- L19 `NAMES` (constant)
- L37 `WORDS` (constant)
- L53 `FW_FILES` (constant)
- L56 def `frameworks`
- L61 def `cases`
- L82 def `run_case`
- L109 def `main`

### `tests/e2e_crash.py` (98 lines)
End-to-end crash check with a REAL crash (Windows only, about 1 minute, not part of the unit suite).
Uses: manager_ui/controller.py, shared/store.py, tests/helpers.py

- L24 `PY` (constant)
- L52 def `play`: Start the 'game' like a launcher would; the manager only watches.

### `tests/fake_game.py` (45 lines)
Stand-in for Cyberpunk2077.exe in tests/e2e_crash.py.

- L25 class `ExceptionInfo`
- L31 def `reporter`

### `tests/helpers.py` (43 lines)
-

- L6 def `make_zip`: files: {"inner/path": "text" or bytes}
- L14 def `rdar`: Bytes of a minimal .archive holding the given resource hashes.
- L21 def `fake_game`
- L29 def `mod`
- L35 def `stage`: Write staging files for mod m and add it to the store.

### `tests/test_ai.py` (187 lines)
The AI-app link (MCP server and its tools) and the local AI's answer checks, with no real AI app or model.
Uses: ai_link/mcp.py, ai_link/tools.py, crash_doctor/doctor.py, local_ai/llm.py, shared/store.py, tests/helpers.py

- L19 def `rpc`
- L23 class `Mcp`
- L47 class `Tools`
- L89 class `LocalAi`

### `tests/test_app.py` (151 lines)
Start-up hand-over in app.main, on a private test pipe; the window itself is replaced by a stub.
Uses: app.py, manager_ui/ui.py

- L16 `LINK` (constant)
- L19 class `StartUp`

### `tests/test_browser.py` (338 lines)
The hidden-browser auto-clicker: WebSocket framing, the nxm:// capture and the Clicker flow, plus the controller wiring (a waiting job goes to the ...
Uses: downloads/nexus_browser.py, manager_ui/controller.py, shared/store.py, tests/helpers.py

- L21 def `wait_for`
- L30 class `WsFraming`
- L81 class `ScanNxm`
- L88 class `FakeTab`: A DevTools tab that answers with per-JS values; callables answer freshly each time.
- L105 class `FakeBrowser`
- L123 def `job`
- L127 class `ClickerFlow`
- L215 class `FakeClicker`: Stands in for the real Clicker in the controller wiring test: records the jobs it is asked to click.
- L228 class `FindBrowser`
- L243 class `CloseTab`
- L268 class `Wiring`: The controller hands waiting jobs to the clicker, not to the user's browser, when the setting is on.

### `tests/test_code_map.py` (28 lines)
tools/code_map.py: the generated index of CODE_MAP.md.

- L6 `ROOT` (constant)
- L12 class `Index`

### `tests/test_controller.py` (485 lines)
-
Uses: manager_ui/controller.py, shared/store.py, tests/helpers.py

- L17 def `wait_idle`
- L28 class `Pipeline`

### `tests/test_deploy.py` (217 lines)
-
Uses: installer/deploy.py, shared/store.py, tests/helpers.py

- L11 class `Deploy`

### `tests/test_doctor.py` (426 lines)
-
Uses: crash_doctor/doctor.py, crash_doctor/watch.py, shared/store.py, tests/helpers.py

- L19 `EVENTS` (constant)
- L35 def `minidump`: A small minidump: exception (none when crash_addr is None, like a freeze snapshot), module list, and thread `tid` whose stack holds stack_words, th...
- L66 class `Doctor`

### `tests/test_install.py` (174 lines)
-
Uses: installer/install.py, tests/helpers.py

- L11 `FOMOD` (constant)
- L34 class `Install`

### `tests/test_links.py` (155 lines)
-
Uses: downloads/fetch.py, downloads/nexus.py, manager_ui/ui.py

- L10 class `FileNames`
- L32 class `AppUpdate`
- L47 class `Outdated`
- L56 class `GithubCopy`
- L75 class `Links`
- L122 class `Browse`

### `tests/test_ui.py` (494 lines)
Builds the real window (hidden) on a throwaway store and drives its actions.
Uses: manager_ui/ui.py, shared/store.py, tests/helpers.py

- L20 class `Window`

### `tests/test_video.py` (156 lines)
Find mod from video, offline: pages and Nexus answers are canned.
Uses: downloads/nexus.py, manager_ui/controller.py, video_finder/finder.py

- L12 `NAMES` (constant)
- L13 `FOUND` (constant)
- L18 def `fake_gql`
- L28 def `youtube`
- L32 class `Finder`
- L124 def `resolves_to`
- L128 class `PublicPagesOnly`

### `tests/test_virus_scan.py` (33 lines)
Microsoft Defender result handling.
Uses: virus_scan/scan.py

- L9 `FOUND` (constant)
- L15 class `Scan`

### `video_finder/finder.py` (186 lines)
Find the Cyberpunk 2077 mods a video shows, from the text around it: mod links in the description first, else a Nexus name search with the title, t...
Uses: downloads/nexus.py
Used by: ai_link/tools.py, manager_ui/controller.py

- L16 `HEADERS` (constant)
- L17 `LINK` (constant)
- L18 `CHAPTER` (constant)
- L19 `NOISE` (constant)
- L25 def `public`: Refuse a link to this PC or the local network (a router page, another app's local server): the link comes from the user, an AI app or a redirect, a...
- L37 class `_PublicRedirects`
  - L38 `.redirect_request`
- L43 `OPENER` (constant)
- L46 def `page`: The page at url as text, and the address it ended at after redirects.
- L55 def `youtube_id`
- L67 def `_json_after`: The JSON value that starts after `marker` in text, or None.
- L78 def `_meta`: {name: content} of a page's <meta> tags (og:title, description, ...).
- L87 def `video_text`: (title, description or caption) of the video at url.
- L119 def `links`: Mods linked in the text: Nexus mods and collections for Cyberpunk, and GitHub repositories.
- L152 def `phrases`: Word lists worth a Nexus name search: the title, then the chapter titles or else the first lines of the text.
- L166 def `find`: (video title, [{"name", "url", "why", "endorsements"}]) for a video link, or for pasted text such as a caption or a mod name.

### `virus_scan/scan.py` (32 lines)
Scan a downloaded file with Microsoft Defender (built into Windows, no admin needed).
Used by: manager_ui/controller.py

- L6 `NO_WINDOW` (constant)
- L9 def `defender`
- L15 def `scan`: (True, '') clean, (False, detail) threat found, (None, detail) could not scan.
<!-- END GENERATED -->
