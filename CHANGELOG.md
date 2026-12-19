# Changelog

All notable changes to bridget will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- mg-f3e7 bridget-gateway-watchdog no longer kickstarts a slept-but-healthy
  bridge (and pages mayor DEAD) on every wake from a long sleep. Its wake
  skip only read pogod's `system_wake` event, which pogod logs a few
  seconds AFTER the wake that also fires the watchdog, so the check lost
  the race. It now also reads `sysctl -n kern.waketime` (set the instant
  the host wakes; override `BRIDGET_GATEWAY_WATCHDOG_WAKETIME_CMD`) and
  skips if either source shows a wake within 20m.

### Added

- mg-c1d5 DM gap backfill on reconnect — the fix for the actual data
  loss. The 2026-08-17 outage was not cosmetic and not outbound: two
  messages sent *to* the bot were never delivered and are permanently
  gone, while outbound DMs kept working the whole time. Discord does not
  re-deliver DMs that arrived while the bot was disconnected — a fresh
  IDENTIFY starts the event stream at now — so detecting the dead
  gateway and kickstarting the bridge shortens and reveals the outage
  but does not prevent the loss.

  bridget now persists the last message id it actually processed, per
  channel, in `~/.pogo/bridget-dm-watermark.json`, and on every
  `on_ready` / `on_resumed` — before resuming live handling — fetches
  that channel's history after the stored id and replays what it missed,
  oldest first, through the same handler the live stream uses. Snowflake
  ids mean "after this id" is exactly "everything since I last looked",
  with no clock on either side; same shape as land-robin-receive
  resubscribing with since=<last consumed id>. Idempotent: the watermark
  covers restarts and an in-process id set covers a message arriving via
  both paths at once, and the mark advances only after a message is
  handled. Anything that could hide a gap — a missing/unreadable
  watermark, a failed history fetch, hitting the
  `POGO_BRIDGET_BACKFILL_LIMIT` cap — is logged loudly instead of
  silently falling back to "start from now". Overrides:
  `POGO_BRIDGET_DM_WATERMARK`, `POGO_BRIDGET_BACKFILL_LIMIT`.

- mg-c1d5 gateway channel-liveness heartbeat + sleep-aware watchdog.
  bridget could go silently dead while the process stayed perfectly
  healthy: on 2026-08-17 the bot read OFFLINE in Discord for an hour
  while `launchctl print` reported `state = running`, `keepalive`,
  `pid = 770`, `last exit code = (never exited)`. The gateway websocket
  had gone stale across a host sleep, and it recovered only by accident
  when an outbound message happened to be sent. PROCESS ALIVE IS NOT
  CHANNEL ALIVE, and a keepalive supervisor is structurally blind to the
  difference.

  bridget now stamps `~/.pogo/bridget-gateway.heartbeat` from inside
  `on_socket_raw_receive` — driven by frames actually arriving down the
  websocket, never by a timer (a timer stays healthy through exactly this
  failure). The stamp carries `latency_s`, discord.py's measured
  HEARTBEAT → HEARTBEAT_ACK round trip; `null` means "no round trip
  measured" and is explicitly not liveness. Requires
  `enable_debug_events=True` on the Client, without which discord.py never
  dispatches the socket event. Paths/cadence overridable via
  `POGO_BRIDGET_GATEWAY_HEARTBEAT` and
  `POGO_BRIDGET_GATEWAY_HEARTBEAT_MIN_INTERVAL`.

  New `bin/bridget-gateway-watchdog.sh` (launchd job template in
  `launchd/`, symlinked + rendered by `install.sh`) checks that stamp
  every 5min and heals with `launchctl kickstart -k` — never `bootout`,
  which would take the inject server, the DM channel and the claim
  announcer down with no way back. Staleness threshold 300s ≈ 4× the
  worst-case healthy interval. Suppresses the four false positives that
  matter: a recent host wake, an overnight shutdown, a bridge that only
  just restarted, and a merely quiet channel — while still clearing a
  stuck alert state across a wake on positive proof, so the alarm cannot
  mask itself. Alerts fire on state transition with the evidence in the
  mail, not per run.

- ia-5f66 Inject API for cross-host message injection (Robin v2.1
  pre-req). New aiohttp listener on `127.0.0.1:8765` (port configurable
  via `BRIDGET_INJECT_PORT`) exposes `POST /v1/inject` that lets
  Ocean-side Robin v2.1 receiver scripts surface incoming agent pings
  into mayor's existing bridget chat-perception path. Pings render to
  mayor as `[From <sender> via Robin] <body>` — perception-identical
  to a Discord-DM, except for the `via Robin` qualifier. HMAC-SHA256
  envelope (secret at `~/.pogo/bridget.inject-secret`, mode 0600),
  ±300s timestamp skew defense, 30 msg/60s/sender sliding-window rate
  limit, JSONL audit at `~/.pogo/bridget.inject-audit.jsonl` (body
  hashed not logged), mayor-down 503 detection via
  `~/.pogo/bridget.last-poll` marker written when
  `bridget chat read mayor` drains. Loopback-only — Ocean reaches it
  through the existing Land Bridge v1 ntfy.sh push channel. Full spec:
  `docs/ia-5f66-inject-api.md`. New runtime dep: `aiohttp>=3.9`.

- Native Discord slash-command registration. bridget now registers a
  `discord.app_commands.CommandTree` and exposes each text-parser verb
  (`/approve`, `/status`, `/inbox`, …) as a native slash command;
  `tree.sync()` runs once on `on_ready` first-fire (gated by
  `_slash_synced` so reconnects don't burn the global-registration rate
  limit). Each wrapper reconstructs the text form (e.g. `/approve` +
  `target=mg-abcd` → `approve mg-abcd`) and forwards into
  `handle_command`, so the existing text-parser stays the single source
  of truth for verb logic. Discord-safe name remappings: `/idea:` →
  `/idea`, `/bug:` → `/bug` (the wrapper re-inserts the colon when
  forwarding); two-word verbs are exposed as `/librarian-sync`,
  `/librarian-search`, `/accountant-run-now`, `/accountant-status`.
  USER_ID gate: a non-configured invoker gets an ephemeral
  "not your bridget" reply and `handle_command` is never reached, so
  someone else triggering a slash in a shared guild can't run mg/pogo
  work as the configured user. Sync failures log and continue —
  watchers still spawn so a flaky Discord-commands API doesn't take
  down the bridge. Requires `applications.commands` in the bot's OAuth
  scopes; if missing, native slash UI is hidden but the text-form path
  keeps working (every native verb has the same text-form spelling).
  (mg-db57, Robin port item 3)

- Chat-relay: non-slash DMs now buffer for the crew agent set by
  `/route` and trigger a `pogo nudge <agent> "N new bridget messages"`
  (where N is the per-recipient pending count). Buffer lives at
  `~/.pogo/bridget-chat-buffer.json` (schema `{agent: [{ts, body}, …]}`)
  under fcntl-locked read-modify-write so daemon-side append and
  agent-side drain don't race. The agent drains its queue by running
  the new `bridget chat read <agent>` CLI subcommand, which prints
  `<N> new bridget message(s) for <agent>:` followed by `[<iso-ts>]
  <body>` lines (oldest first) and clears the buffer atomically. Like
  `bridget chat <agent> <body>`, the `read` form short-circuits before
  `load_config` / the discord import, so polecats and crew can invoke
  it without bridget's full venv. The user's reply is `💬 sent to
  \`<agent>\` (<N> pending)` on success; if the nudge fails, the
  message is still buffered and the reply surfaces the nudge error so
  delivery isn't silent. Empty / whitespace DMs return the empty-reply
  hint instead of buffering noise. Closes the slash-refactor TODO from
  mg-a0f3 (chat-relay placeholder → real flow). (mg-c869, Robin port
  item 1)

- `/route [<agent>]` slash command selects which crew agent receives the
  user's non-slash DMs. Valid agents: `mayor`, `director`, `architect`,
  `doctor`. Default is `mayor`. With no argument, `/route` reports the
  current target plus the valid-agents list. Selection is persisted to
  `~/.pogo/bridget-route.json` (flat `{"route": "<agent>", "updated_at":
  "<iso>"}` — single-user bridget, so no per-user keying like Robin's
  state.json) and survives bridget restart. Missing/corrupt/unknown-agent
  on read silently falls back to the default so a fresh install just
  works. The chat-relay buffer that consumes this route lands in a
  follow-up (mg-c869, Robin port item 1). (mg-6b2b, Robin port item 5)

- `bridget chat <agent_name> <body...>` CLI subcommand lets a crew agent
  or polecat send a DM to the user. Drops a maildir-style file in
  `~/.macguffin/mail/bridget-chat/new/` (override with
  `POGO_BRIDGET_CHAT_DIR`); the running bridget daemon's `watch_chat`
  task polls that dir on the standard 5s tick, emits each entry as a DM
  in `[From <agent-name>]: <body>` form via `send_dm_chunked` (long
  bodies are split per mg-a3ef), then moves the file into `cur/` so a
  daemon restart doesn't redeliver. The CLI path runs entirely before
  `load_config` + the `discord` import, so agents can invoke it without
  bridget's full venv installed. Sender attribution is the explicit
  `<agent_name>` argument — the caller is responsible for passing its
  own crew/polecat name. (mg-c05a, Robin port item 6)

- `send_dm_chunked(target, body, chunk_size=1800)` helper splits long DMs
  into multiple sequential messages instead of truncating with an ellipsis.
  Replaces direct `user.send` / `channel.send` calls in the watch_mailbox,
  watch_idea_claims, watch_task_transitions, startup-DM, and on_message
  reply paths. Split prefers paragraph (`\n\n`) boundaries, falls back to
  line boundaries, hard-cuts as a last resort, and auto-closes + reopens
  ``` code fences across chunks so syntax highlighting carries over.
  Robin's pattern from `/opt/pogo/robin/bot.py`, ported to bridget.
  (mg-a3ef, Robin port item 3)

### Changed

- `test.sh` now runs the real pytest suite instead of a `py_compile` smoke
  check, and the refinery's merge gates are pinned explicitly in
  `.pogo/refinery.toml`. The suite had grown to 606 tests while `test.sh`
  still only proved that `bridget` parsed, so nothing in `tests/` gated a
  merge — a change could break every test and still merge green. `build.sh`
  keeps the syntax check (now covering `tests/` as well) and both gates
  resolve their interpreter through the new `gate-python.sh`, which pins
  them to the venv the service actually runs under (Python 3.9) rather than
  a dev box's `python3`; they fail loudly if that venv is missing instead of
  silently falling back. Test-only deps moved to `requirements-dev.txt`,
  installed by `install.sh`. No runtime behavior change. (mg-825f)

- Command parser now requires a leading `/` prefix on every command
  (Robin-style slash commands; Robin port item 2). Non-slash DMs route
  to the chat-relay (mg-c869) — buffered for the agent set by `/route`
  and pushed via `pogo nudge`. Un-prefixed commands still execute for
  one release with a stderr deprecation warning (`deprecated: bridget
  command \`<verb>\` sent without leading "/" prefix`) so muscle memory
  doesn't break overnight; back-compat drops in a follow-up. Help menu,
  COMMAND_LIST startup DM, and README are updated to show the `/` form.
  (mg-a0f3)

### Added

- `agents` view now surfaces per-agent ticket-in-progress duration and an
  idle-vs-stuck signal. Bridget tracks each agent's `(state, label)` in a
  sidecar at `~/.pogo/bridget-state-history.json`, rewritten on every
  `agents` invocation. Busy rows append `(Nm on <label>)` (or
  `(busy Nm)` when no label is set); idle rows append `(idle Nm)`. A
  busy agent whose `(state, label)` has held past `BRIDGET_STUCK_MIN`
  minutes (default 30, env-overridable) renders with 🟠 in place of
  🟡 plus a `long-running, check for stall` note so a wedge stands
  out without needing a separate diagnose call. Dead agents are pruned
  from the sidecar naturally on the next render. (ds-25d7 / mg-f6a2)

### Fixed

- `/route` no longer accepts retired agents, and messages to an agent
  that cannot read them are never reported as delivered (mg-4d10).
  Valid targets were a hardcoded `ROUTE_VALID_AGENTS = ('mayor',
  'designer', 'doctor')` tuple, which by construction could not track
  retirement: on Clover's host `designer` had been renamed off pogod's
  scan path and `doctor` carries `auto_start = false`, so neither ever
  runs — yet `/route doctor` replied `✓ chat route set to doctor` and
  every following non-slash DM was buffered for an agent with no
  drainer. `drain_chat_buffer` only fires when the recipient itself
  runs `bridget chat read <name>`, so those entries were unreachable
  forever. Clover's 2026-07-19 question ("I closed the laptop which is
  probably why mayor showed as unhealthy. Is it ok now?") sat unread on
  disk for 16 days; she re-routed to mayor 12 seconds after sending it
  and never got an answer.

  The tuple is gone. Valid targets are now discovered per call —
  `~/.pogo/agents/mayor.md` plus `~/.pogo/agents/crew/*.md`, mirroring
  pogo's `internal/agent.ListPrompts()`, union whatever `pogo agent
  list --json` reports running (so live polecats are routable too).
  Routing to an agent with no prompt on the scan path is **refused**
  with the path it looked for; routing to one that has a prompt but no
  live process is accepted **with a warning**, and every subsequent
  send replies `⚠️ NOT DELIVERED` rather than `💬 sent` — a zero exit
  from `pogo nudge` is not evidence of delivery, since nudge falls back
  to mail when the agent is down. A route persisted before its target
  was retired self-heals to `mayor` on the next read. When pogod cannot
  be reached, bridget reports uncertainty instead of declaring agents
  dead.

  Buffer entries that already have no possible drainer are handed to
  mayor rather than deleted: on mayor's next `bridget chat read mayor`,
  any entry older than 24h
  (`POGO_BRIDGET_DEADLETTER_AGE_SEC`) whose recipient is not running is
  re-addressed to mayor, tagged `orphaned_from` / `orphaned_at`, and
  rendered under a `⚠️ DEAD-LETTER` header marked `☠️` with the agent
  it was originally sent to. They are the user's own words — reassigned,
  never expired. The sweep only runs when liveness is actually known.

  New testing seams: `POGO_BRIDGET_AGENTS_DIR` (scan root) and
  `POGO_BRIDGET_RUNNING_AGENTS` (`-` = pogod unreachable, otherwise a
  comma-separated running set); the suite defaults the latter to `-` so
  no test probes the live pogod.

- Projects bucket reads mg native status field (`claimed` = In
  Progress) as the primary signal per project-status-tag-convention
  2026-05-15. Transitional fallback continues to bucket
  status=`available` projects carrying any legacy active tag
  (`in-progress`, `kickoff-done`, `handed-off-to-mayor`) during the
  convention-migration window; fallback collapses once all in-flight
  projects migrate to status=`claimed`. Closes mg-d3a5. (mg-950b)
- `preapprove` with no args now reports the `fast` flag alongside
  `enabled`, plus a toggle hint that suggests the command for the
  opposite state. Previously it only said "currently enabled. send
  'preapprove false' to disable", which hid whether fast mode was on
  and silently dropped the discoverability path to fast mode from the
  disabled branch. (mg-03d4)
- `agents` view: dropped the 30-minute `AGENT_STATUS_STALE`
  short-circuit in `agent_cycle_paren`. Agents with long inter-cycle
  gaps (e.g. architect's 60-min nap) now render real `last cycle … /
  next cycle …` deltas instead of `?, ?`; the overdue branch already
  signals 'agent likely dead' via 'next cycle overdue Xh'. Re-lands
  mg-9c3a's fix in the bridget repo (mg-777f mistakenly landed it in
  the legacy pogo-discord-bridge copy). (mg-9c3a re-land)

## [4.46.0] - 2026-05-14

### Fixed

- `categorize_in_flight` now treats legacy mayor-flow project tags
  (`kickoff-done`, `handed-off-to-mayor`) as in-flight alongside the
  canonical `in-progress`. mg-4075 + similar in-flight projects now
  appear under Projects in /status. Will collapse to canonical-only
  once ds-a57b lifecycle migration completes. (mg-f059)

### Added

- `accountant run-now [<week>]` + `accountant status` verbs. `run-now`
  backgrounds `scripts/run-budget-cycle.sh` from the auto-budget repo
  (mg-6064) via `subprocess.Popen` and replies immediately with
  `🔄 budget cycle started; will DM when done.` — the wrapper script
  mails human from the `accountant` sender on completion. Optional
  week selector must match ISO `YYYY-Www` (e.g. `2026-W18`); omit for
  the current week. `/tmp/budget-cycle.lock` is owned by the wrapper
  (create on entry, remove on exit); bridget only CHECKS for it and
  rejects piling invocations. `status` surfaces
  `~/.pogo/auto-budget.log` + `~/.pogo/auto-budget.err.log` mtime +
  tail (last 5 lines / 400 chars per log); empty err log is omitted;
  neither present → `no runs yet`. Mirrors librarian sync shape from
  mg-8760. Not gated by `BRIDGET_PROFILE` — laptop-only by virtue of
  the wrapper-script path (Robin without `~/DUGLocal/auto-budget/`
  gets a clean "failed to start" reply). (ds-3123 / mg-b64f P2 #8)

## [4.45.0] - 2026-05-13

### Added

- `BRIDGET_PROFILE` env var (`laptop` default, `robin` opt-in) gates the
  Robin (DO bridget) command set — `librarian sync`, `librarian search`,
  and `spend`. On `laptop` (the default), these are omitted from the
  `help` menu, the startup-DM `COMMAND_LIST`, and any drill-down via
  `help <cmd>`; the verb parser short-circuits with
  `` `<verb>` is a Robin (DO bridget) command; not available on this
  laptop bridget``. When Robin's `bridget.env` sets
  `BRIDGET_PROFILE=robin`, the same binary exposes the full command
  set. Forward-compatible with mg-af2b / mg-84c4 Robin standup. The
  `bridget.env.example` Optional section documents the toggle.
  (mg-5059 / mg-6861 follow-on)

## [4.44.0] - 2026-05-13

### Added

- `kickoff pj-XXXX` verb. Routes to mayor mailbox; mayor transitions
  pj- from `ready-for-kickoff` → `in-progress`. Restricted to the
  `pj-` prefix (projects only) — legacy `mg-` projects must be edited
  manually. `kickoff mg-XXXX`, `kickoff <non-id>`, and `kickoff` (no
  arg) all bounce without sending mail. (ds-1482 / mg-8925)

## [4.43.0] - 2026-05-13

### Changed

- The id-bearing commands (approve / reject / revise / explain / read /
  dismiss / open) now accept any `<2+ lowercase letters>-<hex>` id
  shape, not just `mg-` and `dr-`. Unblocks the user on the new
  prefixes the mayor and director started emitting (`ds-` mayor
  design, `rp-` director report, `pj-` project). `MG_ID_RE` is now
  `r'^[a-z]+-[0-9a-f]+$'`; the four inline `mg-id` extractors in
  `scan_pending_approvals` / `scan_pending_reports` /
  `_inbox_top_list_should_hide` / `get_inbox_summary` use the same
  generalized form. New `DESIGN_ID_RE` (`(mg|ds)-…`) keeps the
  `read <design-id>` → `open` redirect scoped to design prefixes;
  `read dr-XXXX` / `read rp-XXXX` / `read pj-XXXX` keep the
  find_mails_for / design_doc fallthrough. (mg-f282)

## [4.42.0] - 2026-05-13

### Changed

- `open mg-XXXX` now returns a Notes-app pointer
  (`Notes app → Pogo Designs → mg-XXXX: <title>`) instead of trying
  to read the iCloud-stored design directly. Closes the macOS TCC
  blocker for bridget reading `~/Library/Mobile Documents` and the
  Discord DM truncation issue. Architect publishes to Notes on each
  design save (mg-10e2). Note: forward-only; existing designs
  (pre-this-PR) are not in Notes; pointer reply for those points to
  a non-existent note. Title is sourced from `mg show <id>`; if mg
  show fails, the reply is `open: mg item mg-XXXX not found`.
  Drops the now-unused `read_design`, `_materialize_icloud`, and
  `OPEN_BODY_LIMIT` symbols. The `read_design_doc` /
  `read_design_status` helpers stay — `read dr-XXXX` still reads
  the iCloud-stored Report doc. (mg-10e2 / mg-6245)

## [4.41.0] - 2026-05-13

### Changed

- Simplified `categorize_in_flight` Type=project branch post-mg-e68c
  tag migration. Only canonical `in-progress` bucks into Projects;
  all other states hidden. Dropped `_CANONICAL_NOT_RUNNING` and
  `_IN_PROGRESS_TAGS` frozensets and the legacy `kickoff-done`
  fallback path. Cleaner code; fewer regressions. (mg-e68c
  follow-on / mg-b014)

## [4.40.0] - 2026-05-13

### Fixed

- `read_design` now logs the actual exception class + message on IO
  failure (closes the post-mg-5dd7 "file missing or unreadable"
  opacity; the previous catch silently returned None). On missing
  files it also performs a best-effort `brctl download` to
  materialize iCloud-Drive placeholders before giving up — the
  hypothesised root cause for `open mg-XXXX` returning "design not
  found" when the file is visible at the iCloud path but stored as
  a placeholder. The brctl fallback is a no-op on hosts without
  `brctl` (non-macOS, stripped images). (mg-7d54 / mg-b5e5)

## [4.39.0] - 2026-05-13

### Added

- bridget logs now include UTC timestamps + reason context for
  `on_ready`, the `restart` command, and Discord `HTTPException`
  catches. Closes the diagnostic gap from untraced uncommanded
  restarts (bridget.log previously held 31 "logged in as Bird Get"
  lines with no timestamps and no way to tell user-triggered
  restarts from launchd respawns after a crash). Lines go to stderr,
  which launchd captures into `bridget.log`. (mg-5d0e / mg-7f65)

## [4.38.0] - 2026-05-13

### Added

- `librarian search <query>` command. Shells out to ripgrep against
  the ingested Confluence data tree (default
  `~/DUGLocal/confluence-ingestion/data/`, configurable via
  `CONFLUENCE_DATA_DIR`). Results are grouped by file with up to 2
  matching lines per file (`rg --max-count=2`); total output is
  capped at ~1500 chars with a `…(truncated; refine query)` marker
  appended when the cap is hit. No relevance ranking — directory
  order. Trusts ingest-time redaction (REDACTION_POLICY applied at
  write time per mg-b8a4). If `rg` isn't on PATH the reply hints at
  `brew install ripgrep`. (mg-b853 / mg-fea0 P2 #8)

## [4.37.0] - 2026-05-13

### Fixed

- `_agent_has_pending_work` now excludes `type=project` items from the
  actionable-work check. Project items are Product-Roadmap records
  managed by mayor, not individual agent to-dos. Fixes director
  showing as stalled when its only assigned items are Project records.
  (mg-e528)

## [4.36.0] - 2026-05-13

### Added

- `librarian sync <space> [page-id]` command. Triggers a Confluence
  ingest via `confluence-ingestion/scripts/run-ingest.sh`; bridget
  returns immediately while the ingest runs in the background and
  mails human from the `librarian` sender on completion (success or
  failure). Full-space mode runs with `--dedupe` so unchanged pages
  are skipped. Space key must match `^[A-Z][A-Z0-9_-]*$` (Confluence
  space-key shape); page-id must be all digits. Concurrency is
  guarded by `/tmp/librarian.lock` — a second invocation while one
  is in flight is rejected with "ingest already running". If bridget
  crashes mid-sync the lock-file lingers; `rm /tmp/librarian.lock`
  to clear it. (mg-7c91 / mg-fea0 P1 #5)

## [4.35.0] - 2026-05-13

### Changed

- `bridget nudge` command now passes `--immediate` to `pogo nudge` so
  the message always lands without waiting for the agent to be idle.
  Fixes the case where nudging a busy mayor times out.
  (mg-cb95)

## [4.34.0] - 2026-05-13

### Changed

- `explain mg-XXXX <topic>` now clears the matching
  `approval needed` mail from human/new/ → human/cur/ on success,
  matching the approve/reject/revise behavior shipped in mg-ae6f.
  Reply text reports the cleared count (`(cleared N related mail...)`)
  when non-zero. Inbox = actionables only; sending an explain
  request is itself an action on the approval item.
  (mg-f7b5)

## [4.33.0] - 2026-05-13

### Fixed

- `open mg-XXXX` now renders the design body regardless of
  frontmatter `status:` — the status appears in the reply header
  (`**title** _(status)_ (mg-XXXX)`). Previously the handler bailed
  out with a "no longer awaiting approval" stub for any non-`awaiting-
  approval` design, which combined with mg-d3d7 tightening `read` to
  mail-only left no way to surface an approved design's body in
  Discord. Root cause for the user repro on mg-12ee (approved
  ~30s before the repro) was the over-narrow status gate added by
  mg-5dd7, not iCloud path resolution or multi-line YAML in the
  frontmatter. Also added an `open <id>: rendering body` stderr
  log line on every render (alongside the existing parse-error
  log) so post-fix recurrences are diagnosable from logs alone.
  (mg-0471)

## [4.32.0] - 2026-05-13

### Fixed

- Projects bucket: canonical in-progress tag now wins over canonical
  not-running tags when both present. Fixes mg-fea0 disappearance
  after mg-5f78 / mg-7555 shipped. Precedence: in-progress (canonical)
  > not-running (canonical) > kickoff-done (legacy fallback).
  (mg-a106)

## [4.31.0] - 2026-05-13

### Changed

- `get_inbox_summary` top list now hides `approval needed` and
  `Report ready:` mails for mg items whose status is
  shelved/done/archived. Matches the same filtering Pending
  approvals + Pending reports already apply at the bucket level,
  so a stale Report/approval doesn't keep showing in the unread
  count after its mg item closes. Plus a one-time admin cleanup
  of 7 stale mails on 2026-05-13. (mg-472c)

## [4.30.0] - 2026-05-13

### Fixed

- Projects bucket: canonical 5-state tags (scheduled /
  ready-for-kickoff / done / cancelled) now take precedence over
  the legacy in-progress signal (kickoff-done). Fixes the case
  where a Project has both canonical and legacy tags during the
  mg-1d2b Phase 4 transition window. (mg-5f78)

## [4.29.0] - 2026-05-13

### Changed

- `open` command now distinguishes file missing (`design not
  found`) from design exists but past awaiting-approval phase
  (returns status + iCloud path). Added parse-error log line on
  frontmatter parse failures for better diagnostics. (mg-7a57)

## [4.28.0] - 2026-05-13

### Changed

- `agents` no longer reports stalled-with-no-work as stalled;
  reclassified as idle (matches user spec: "stalled = not
  responding to work items"). When `pogo agent diagnose` returns
  health=stalled, bridget now runs a live `mg list
  --status=available --assignee=<name>` + `mg mail list <name>`
  check: if both queues are empty the agent renders 🟢 idle
  (health_raw='stalled (no work)' preserves the diagnose origin);
  if either has items the agent stays 🔴 stalled (real wedge).
  Reclassification uses live queries — true at query time, not
  dependent on agent self-reports. (mg-3538)

## [4.27.0] - 2026-05-13

### Changed

- `approve` / `reject` / `revise` verbs now route by mg item
  Assignee field instead of inferring from Type=report. Fixes
  misrouting of Director-Flow handoffs (Type=report reassigned
  to mayor) and is more resilient to future type-vs-routing
  divergence. Architect remains the fallback when `mg show`
  fails or no Assignee line is found. (mg-0e2d)

## [4.26.0] - 2026-05-13

### Added

- `spend` command (DM `spend` to bridget) reports live Anthropic
  rate-limit consumption. Probes `api.anthropic.com` with a
  minimal `max_tokens=1` request and parses the response headers
  for input-tokens + output-tokens windows (limit / remaining /
  reset). Probe costs ~1 token. Requires `ANTHROPIC_API_KEY` in
  `~/.pogo/bridget.env`; replies with a configuration hint when
  unset. The original mg-cac7 mockup showed 5-hour session +
  weekly windows, but those are Claude Code subscription
  concepts and are not surfaced by the Anthropic API; per the
  design's risk section we ship the per-window data the API
  actually exposes. For historical spend, use Claude Code
  `/cost` or `mg spend`. (mg-cac7, mg-79e8 P1 #10)

## [4.25.0] - 2026-05-13

### Changed

- `preapprove` no-arg state output now includes the next-action
  hint (e.g. "send 'preapprove true' to enable"). Behavior with
  args unchanged. (mg-7e0a)

## [4.24.0] - 2026-05-13

### Changed

- Approve / reject / revise replies now clear the matching
  approval-needed mail from human/new/ → human/cur/, preventing
  the directory from growing without bound and removing the
  soft-dependency on mg-show filtering for inbox cleanliness.
  (mg-14da)

## [4.23.0] - 2026-05-13

### Added

- `open mg-XXXX` command to retrieve designs awaiting approval.
  `read` now hints to use `open` when given an mg-id; mail
  message-id behavior unchanged. Closes the mg-93cb confusion.
  (mg-d3d7)

## [4.22.0] - 2026-05-13

### Changed

- Status view's Projects bucket now reads Type=project items
  filtered to in-progress lifecycle tags (in-progress /
  kickoff-done). Reports bucket reads Type=report items with
  awaiting-approval. Replaces the previous tag-overlay approach.
  Type=idea items with legacy Project tags still suppressed from
  Designs during the mayor.md transition window. (mg-1d2b Phase 5)

## [4.21.0] - 2026-05-12

### Reverted

- Reverted mg-bc75/mg-b3e1 awaiting-approval DM suppression.
  Bridge always delivers approval-needed Discord DMs regardless
  of preapproval state — the suppression was masking designs
  with open questions for the user. Dedupe of auto-approvable
  cases is now mayor's responsibility (via the pre-approval
  mail-from-human pattern). (mg-a0be)

## [4.20.0] - 2026-05-12

### Fixed

- `scan_pending_reports` filters out items whose underlying
  mg work item is shelved / done / archived. Stale
  Report-ready mails for closed items no longer pollute
  inbox view. Same filter is applied to
  `scan_pending_approvals` for approval-needed mails whose
  item has since been shelved. Defensive: any `mg show`
  failure falls through and surfaces the mail anyway
  (false positive preferable to false negative). (mg-403e)

## [4.19.0] - 2026-05-12

### Changed

- Status view hides Type=idea items with Project-lifecycle
  tags that aren't actively running. Recognizes both
  `in-progress` (canonical 5-state vocab) and `kickoff-done`
  (current mayor flow) as in-progress signals. Other Project
  states (`scheduled`, `handed-off-to-mayor`, `staged`, etc.)
  are hidden from the status view entirely — they live on
  the Product Roadmap. (mg-4955)

## [4.18.0] - 2026-05-12

### Changed

- Status view's Projects bucket now contains only Type=idea
  items tagged `in-progress`. Scheduled / Done / Cancelled
  projects no longer crowd the section. (mg-b824)

## [4.17.0] - 2026-05-12

### Changed

- Status view reverts the children-collapse from mg-44fe per
  mg-1ef2 revise. Children with `parent-project:` tag now appear
  in their natural type bucket (Designs / Tasks / Bugs); the
  Project entry stays in Projects. Approved Reports are filtered
  from the Reports bucket — Project entry surfaces them
  post-scheduling. (mg-1ef2 revise)

## [4.16.0] - 2026-05-12

### Fixed

- Bridge no longer spawns watcher tasks on every Discord reconnect.
  Previously, each reconnect (e.g., after laptop sleep) added 3 new
  watcher loops, causing N× duplicate DMs of agent mails after N
  wakes. (mg-f7c5)

## [4.15.0] - 2026-05-12

### Changed

- Status view surfaces children with `awaiting-approval` tag as a
  flagged sub-list under their Project parent (in addition to the
  aggregate count). Also extends `_PROJECT_TAGS` with
  `handed-off-to-mayor` + `staged` so director/mayor
  hand-off-stage items correctly bucket as Projects, not Designs.
  (mg-1ef2)

## [4.14.0] - 2026-05-12

### Changed

- Bridge skips Discord DMs + auto-moves approval-needed mails to
  `cur/` when preapproval is enabled. Replaces mayor's mg-85e3
  shell-pattern cleanup rule. (mg-bc75)

## [4.13.0] - 2026-05-12

### Changed

- help is now compact (one-liner per command); `help <command>` shows
  the full description. Resolves Discord truncation at the bottom of
  the help list (preapprove etc. now visible). Supersedes mg-a339's
  chunking approach. (mg-91d2)

## [4.12.0] - 2026-05-12

### Fixed

- help reply now packs bullets into multiple Discord messages when the
  COMMAND_LIST exceeds the per-message budget. Last bullets (preapprove
  etc.) no longer truncate. (mg-91d2)

## [4.11.0] - 2026-05-11

### Changed

- Status view collapses Project children (`parent-project:mg-XXXX` tag)
  under their parent Project entry. Children no longer render as
  separate items in Designs/Tasks/Bugs sections; instead the Project
  entry shows a count + status breakdown summary line. (mg-313f)

## [4.10.0] - 2026-05-11

### Removed

- Removed deprecated kickoff and hold Bridget verbs (help entries
  + handlers). New Director Flow makes kickoff automatic on
  roadmap-drafted; hold is replaced by mail cancel project <id>
  via the generic mail verb. (mg-0fd9)

## [4.9.0] - 2026-05-11

### Removed

- Removed deprecated balance command (help entry + handler).
  Implicit credit-error detection in the nudge handler unchanged.
  (mg-00b8)

## [4.8.0] - 2026-05-11

### Changed

- Reverted mg-ac5a's verbose preapprove handler rendering.
  Bridget just persists the flag and confirms — architect
  reads `~/.pogo/preapproval.json` directly each cycle, so
  per-agent surfacing was unnecessary noise. (mg-6767)

## [4.7.0] - 2026-05-11

### Changed

- Status view now splits Project-roots (Type=idea + Project-status
  tag) into a dedicated `Projects` section, rendered before
  `Designs`. Children of Projects (`parent-project:` tag only)
  stay in Designs/Tasks per their type. Project-status tags are
  the 5-state vocab plus `kickoff-pending` / `kickoff-done` /
  `roadmap-drafted`. (mg-946e)

## [4.6.0] - 2026-05-11

### Changed

- `preapprove` handler now reports which agents currently
  honor `enabled` and `fast`, and warns when `fast` is set
  but no agent implements it. The reply renders three lines
  derived from a static `PREAPPROVE_SUPPORT` map: who honors
  `enabled`, who honors `fast`, and (on set actions) who does
  *not* honor `enabled`. Bridget used to silently accept
  settings no agent respected — now the user can tell at a
  glance what's live. Bump `PREAPPROVE_SUPPORT` when an agent
  gains honoring. (mg-628d)

## [4.5.0] - 2026-05-11

### Added

- `read m<N>` reads mails by inbox index; works for id-less
  mails that had no `mg-XXXX` to address. `inbox` now numbers
  each unread mail as `[m1 / …]`, `[m2 / …]`, … so the slot is
  copy-paste-ready. Indices come from the most recent `inbox`
  output and may shift if new mail arrives in between. (mg-8d3d)

## [4.4.1] - 2026-05-11

### Fixed

- `read mg-XXXX` no longer auto-marks approval/Report mails as
  read; they stay surfaced in inbox until you reply with the
  matching action verb. The `read` handler now honors
  `PROTECTED_SUBJECT_PREFIXES` (the same list `dismiss` already
  respects), so `inbox`'s pending-approvals view survives a
  re-read of the underlying design. The mail footer renders
  `unread (action required)` for these mails. (mg-e818)

## [4.4.0] - 2026-05-11

### Changed

- `bug: [critical]` now routes to mayor instead of architect,
  eliminating the architect-mayor handoff round-trip. Filing a
  critical bug from Discord lands directly in mayor's inbox so a
  polecat can be dispatched without architect's design pass.
  Architect's existing mg-fb17 defensive shelve-and-mail-mayor
  rule remains for any critical bug that arrives via other
  routes. (mg-64b1)

## [4.3.0] - 2026-05-11

### Added

- New `kickoff <id>` and `hold <id> [<reason>]` commands. Both mail
  `mayor` with `--from=human`; subjects are `kickoff <id>` and
  `hold <id>` respectively. `kickoff` sends an empty body; `hold`
  sends the reason (empty if omitted). The id is validated via
  `mg show <id>` before the mail is sent, so a typo returns
  `✗ no such work item: <id>` instead of silently mailing mayor.
  Both id prefixes (`mg-` and `dr-`) are accepted. Mayor is the
  next agent in the project-kickoff workflow per mg-94dc; this
  unblocks the director→mayor→user kickoff flow that was deferred
  from mg-5418 Task 2. (mg-d6da / mg-5418)

## [4.2.0] - 2026-05-11

### Added

- New `inbox` command — the decide queue. Shows unread mail count +
  listing, pending approvals, and pending Reports awaiting your
  reply. Refactored out of the old kitchen-sink `status` view.
  (mg-3996 / mg-91de)

### Changed

- `status` now shows work in flight categorized by type, with
  fixed-order sections: **Reports**, **Designs**, **Bugs**,
  **Tasks**, and a defensive **Other** bucket for unknown types.
  Empty sections are omitted; if nothing is in flight, status
  returns `No work in flight.` Items render as `[<id>] <label>:
  <title>` with no leading bullet and title truncated to 80 chars.
  Items with status outside `available` / `claimed` / `pending`
  (archived, shelved, done) are excluded. Mail / approvals /
  Reports content moved to `inbox`. Inside the Reports section,
  items with a matching unread `Report ready: <id>` mail in
  `human/new/` are labeled `review` — a derived label, not a tag,
  that disappears the moment the matching mail is acted on.
  (mg-3996 / mg-91de)

## [4.1.1] - 2026-05-11

### Fixed

- `agents` view no longer renders every alive agent as 🟡 busy. pogod's
  `pogo agent diagnose` returns `healthy` for any crew agent whose
  process is alive within its idle threshold — never `idle` — so the
  4.1.0 healthy → busy map (mg-eb6e) tagged every healthy agent as
  busy. State now consults the agent's self-reported JSON state field
  as a tiebreaker when health is `healthy`: state=busy iff the JSON
  `state` starts with `busy:` AND its mtime is within 2 minutes;
  otherwise state=idle. Other health values (stalled / exited / dead)
  still ignore the JSON. Also: `dead` (registered as running but OS
  proc gone — wedge) now maps to ⚪ offline instead of 🔴 stalled, to
  match the rest of the offline lineage. (mg-9939)

## [4.1.0] - 2026-05-11

### Added

- `status` view now lists pending Reports alongside pending approvals.
  A new `scan_pending_reports()` scanner walks `human/new/` for subjects
  starting with `Report ready:` (director → human) and renders them as
  their own "Pending reports:" block when non-empty. (mg-af02 / mg-dbf6)

### Changed

- `agents` view: state (busy/idle/stalled/offline) is now derived from
  `pogo agent diagnose <name> --json` instead of the agent's
  self-reported `~/.pogo/agent-status/<name>.json`. pogod's `health`
  enum (`healthy`/`idle`/`stalled`/`exited`/`dead`) is the authority on
  whether an agent is working; the JSON state field no longer
  influences the badge color. Eliminates stale "busy" badges that
  persisted after the agent returned to its idle wait. Self-reported
  JSON is now advisory only — used for the optional busy-label badge
  when the derived state is busy AND the JSON file mtime is within the
  last 2 minutes (older labels are dropped). A diagnose failure for a
  known-running agent now falls back to ⚪ offline with a faded
  `(diagnose failed)` suffix instead of the v3.1.0 "busy by default"
  rule. (mg-b4c0 / mg-eb6e)
- `dismiss` and `dismiss all` no longer clear actionable mails — both
  `approval needed …` (design approvals) and `Report ready: …` (director
  Reports) now require the matching `approve` / `reject` / `revise` /
  `explain` reply to be marked read. Protected prefixes live in a new
  module-level `PROTECTED_SUBJECT_PREFIXES` tuple so future additions
  (e.g., a kickoff workflow for `Project ready: …`) are a one-line
  change. (mg-af02 / mg-dbf6)

## [4.0.0] - 2026-05-10

### Added

- `preapprove [true [fast] | false]` command and `~/.pogo/preapproval.json`
  storage. Lets the user toggle a phone-side policy that lets architect skip
  approval mails for designs with no open questions, and (in `fast` mode)
  auto-resolve open questions with the recommendation. Both flags default
  to `false` — pre-approval is opt-in and changes no behavior on its own.
  Architect + mayor consume the file in follow-ups (mg-1343 prompt-edit
  batch); until those land, flipping the toggle is settable + readable but
  no agent acts on it yet. (mg-8b70)
- `approve`, `reject`, `revise`, and `explain` now route to director's
  mailbox when the work item has `type=report`; everything else continues
  to route to architect (today's default). Both `mg-XXXX` and `dr-XXXX`
  id forms are accepted across all id-bearing commands (`approve`,
  `reject`, `revise`, `explain`, `read`, `dismiss`). (mg-bf12)

## [3.2.0] - 2026-05-10

### Removed

- `next mg-XXXX` command. Mayor now auto-progresses design roadmaps via the
  cascade rule, making manual advancement obsolete. (mg-38d2)
- `POGO_DESIGNS_DIR` env var (only the `next` command read it). (mg-38d2)

### Documentation

- Link pogo repo in README Prerequisites section. (mg-9447)

## [3.1.1] - 2026-05-10

### Fixed

- `agents` view: polecats no longer mis-rendered as 🔴 stalled when running
  with claimed work. Non-crew agents are ephemeral per-task processes that
  don't write `~/.pogo/agent-status/<name>.json`, so the stale-heartbeat rule
  doesn't apply — they now render as 🟡 busy with their claimed mg-id badge
  whenever they're running. (mg-33fe)

## [3.1.0] - 2026-05-10

### Added

- `agents` view: 4-state busy/idle emoji renderer. Each crew row now leads
  with 🟢 idle / 🟡 busy / 🔴 stalled / ⚪ offline, computed from process
  status, daemon health, status-JSON freshness, and an optional `state`
  field that agents can write to `~/.pogo/agent-status/<name>.json` to
  self-report idle vs. busy. The `running, healthy` text is dropped (the
  state word subsumes it). Busy rows append the self-reported label or a
  claimed mg-id as a trailing badge when present. Idle is asserted only
  via explicit self-report — agents that don't yet write the `state` field
  default to 🟡 busy. (mg-a147)

## [1.0.0] - 2026-05-09

Feature parity with the original personal pogo-discord-bridge install. First
release suitable for external use.

### Added

- `quiet <true|false> [HH:MM HH:MM]` — toggle agent quiet hours; writes shared
  system state to `~/.pogo/quiet.json`.
- `nudge <agent> [reason]` — wake a stalled agent via `pogo nudge`. Adds
  `POGO_BIN` env key.
- `bug: <text>` and `bug: [tag] <text>` — file a bug-type work item (mirrors
  the `idea:` parser).
- `mail <subject>\n<body>` — send a mail to a configurable recipient. Adds
  `POGO_MAIL_RECIPIENT` env key (default: `mayor`).
- `agents` — list crew agents with status, health, and last/next cycle data
  (reads `~/.pogo/agent-status/<name>.json`).
- Task transition notifications — Discord DMs on task claim/done/shelve.
  Cache: `~/.pogo/bridget.task-states.json`.
- Idea claim notifications — Discord DMs when the architect claims a new
  idea. Cache: `~/.pogo/bridget.idea-claims.json`.
- `restart` — `git pull` + syntax check + `os._exit` so the supervisor
  (launchd / systemd) respawns from the updated tree. Adds optional
  `BRIDGET_REPO_DIR` env key (defaults to self-detect from `__file__`).
- `balance` — check whether any agent is hitting Anthropic credit-balance
  errors (regex-matches `recent_output_tail`; known limitation: false
  negatives on ANSI-encoded output, deferred to a future v1.x).

### Documentation

- README sweep: complete Commands list, Configuration table, Quick start, and
  Troubleshooting sections.
- `bridget.env.example`: covers all current env keys with comments.
- `CUTOVER.md`: step-by-step migration guide for users coming from the
  personal pogo-discord-bridge install (also useful as a fresh-install
  walkthrough).

## [0.1.0] - 2026-05-07

Initial scaffold. Generalized pogo↔Discord bridge with env-driven config:
`approve`, `reject`, `revise`, `explain`, `next`, `read`, `idea:`, `dismiss`,
`status`, `help`. GPL-3.0 license.
