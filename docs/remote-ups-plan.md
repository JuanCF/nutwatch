# Remote UPS Support — Design Doc and Test Notes

Tracking issue: [#62 — Support connection/monitoring remote UPS](https://github.com/JuanCF/nutwatch/issues/62)

## Overview

NutWatch assumes every UPS is served by the local `upsd`: the `upsc` calls in
`src/backend/utils.py` are hardcoded to `<name>@localhost`, the UPS list comes
from the local `ups.conf`, and history, hooks and Wake-on-LAN identify a UPS by
its bare name. This document collects what is needed to support UPSes that are
not driven by the local NUT server, plus the results of testing the interim
`dummy-ups` workaround.

### What the issue asks for

The reporter runs a second NUT server on another PC in the same network, with
its own UPS, and wants to watch both UPSes from one NutWatch dashboard. That
server already answers `upsc -l <host>` and `upsc <ups>@<host>`, and the
reporter also uses `upscmd` and `upsrw` against it.

### Decisions already made in the issue

| Decision | Source |
|----------|--------|
| Two cases to support: **remote NUT servers** (another `upsd`) and **network-attached UPSes** (own network card, via `snmp-ups` / `netxml-ups`). | Owner's first reply |
| "Supported" means more than reading variables: UPS management in the UI (driver controls hidden for a remote UPS), a scan tool that finds SNMP/XML UPSes and NUT servers, `MONITOR` entries with the right host and credentials, and history/hooks/WOL that don't collide when two servers both have a `ups`. | Owner's first reply |
| **Remote NUT servers go first** (that's the reporter's case). Network-attached UPSes come after. | Owner's second reply |
| `upscmd` / `upsrw` are **not supported even for local UPSes**; they will be a **separate feature**. | Owner's second reply |
| Interim workaround communicated to the reporter: `dummy-ups` with port `upsname@remote-host`, **then change the power value of its `MONITOR` line to `0`** and restart NUT. | Owner's second reply, based on the test below |

## Subfeatures and phases

| Phase | Subfeature | Depends on |
|-------|-----------|------------|
| 0 | Fix the bugs found while testing the workaround (see [Bugs](#part-2--bugs-to-fix-first)) and document the workaround in the README | — |
| 1 | **Remote NUT servers**: add/list/edit/delete remote UPSes, read their status and variables, history, hooks, WOL, notifications (`MONITOR`) | Phase 0 bugs 1–4 |
| 2 | **Scan for NUT servers** on the LAN (`nut-scanner -O`) and "add server → pick UPSes" discovery | Phase 1 |
| 3 | **Network-attached UPSes** (`snmp-ups`, `netxml-ups`): UI presets, SNMP/XML scan, secret handling | Phase 0; independent of 1 for the most part |
| Separate | **`upscmd` / `upsrw`** (instant commands and writable variables), local first, then remote | Phase 1 for the remote part |

---

## Part 1 — Test of the `dummy-ups` workaround (2026-12-21)

The workaround: add a UPS with driver `dummy-ups` and port `upsname@remote-host`.
In "repeater" mode the driver connects to the remote `upsd` and republishes the
UPS through the local `upsd`, so the rest of NutWatch sees it as a local UPS.

### Environment

- Two disposable Docker containers on an isolated network; no published
  ports, no devices, no `--privileged`.
  - `nut-remote`: `upsd` listening on the network, UPS `remoteups` simulated
    with `dummy-ups` reading a `.dev` file (`ups.status`, `battery.charge`,
    `battery.runtime`, `ups.load`, `input.voltage`).
  - `nutwatch`: built from this repo's `Dockerfile` (`main` at `9ec81e3`),
    local UPS `localups` simulated the same way.
- **NUT 2.8.1** on both sides (Ubuntu package `2.8.1-3.1ubuntu2`).
- Changes were made through the NutWatch API with the same request bodies the
  UI sends (`UpsModal.tsx`, `Notifications.tsx`). The UI was not clicked
  through in a browser.
- Before simulating low battery, `SHUTDOWNCMD` was replaced with
  `/bin/sh -c 'date -u +%T.%N >> /tmp/shutdown-called'`. A sidecar with
  `SYS_PTRACE` read the root `upsmon` process memory: the new command was
  present once and `/sbin/shutdown -h +0` zero times. (The Docker image has no
  `/sbin/shutdown` at all.)

The harness files are in the [appendix](#appendix--test-harness) so the test can
be rerun and later turned into an integration test.

### Results

| Test | Result | Evidence |
|------|--------|----------|
| `ups.conf` written, driver starts | Pass | `POST /api/ups` → 201; `[remoteups] driver = dummy-ups / port = remoteups@nut-remote / pollinterval = 5`; `/lib/nut/dummy-ups -a remoteups` running; detail shows `driver.parameter.mode: repeater`. |
| Status and variables in the API | Pass | `GET /api/ups` → `"status":"online"`; `/api/ups/remoteups/detail` → `ups.status OL`, `battery.charge 100`, `battery.runtime 1800`, `ups.load 23`, `input.voltage 230.0`, `device.mfr SimRemote`. |
| History (60 s sampling) | Pass | Samples 60–61 s apart. After changing the remote, the next sample showed `battery.charge 100→87`, `ups.load 23→41`, `input.voltage 230→228.5`. |
| OL→OB propagation | Pass | 7 timed transitions: API changed after **2.2–6.3 s**, hook ran after **2.6–7.0 s**. Chain: remote driver poll (2 s in the test) + repeater `pollinterval` (5 s) + upsmon `POLLFREQ` (5 s); worst case ≈ 12 s. |
| ONBATT / ONLINE hooks for the remote UPS | Pass | 8/8 transitions ran the hook, as user `nut`, with `UPSNAME=remoteups@localhost`. |
| Remote server down, then back | Pass | Stale after ~19 s (`MAXAGE 15`): API status `"unknown"`, detail 500, upsmon `COMMBAD`, history skips samples (local UPS keeps recording). The remote came back **on a different IP** (.2 → .4); NutWatch recovered within 2 s (`COMMOK`), no intervention. The repeater re-resolves the hostname and its process stays alive during the outage. |
| upsmon picks up the new UPS after `POST /api/ups` | **Fail** (API alone) | upsmon not restarted; `upsc -c remoteups@localhost` showed no clients until `restart-all`. The UI's "Restart Driver" button in the save prompt calls `restart-all`, so the UI flow works if the user clicks it. See bug 2. |
| `MONITOR` line written by `add_ups()` | Power is always 1 | `MONITOR remoteups@localhost 1 monuser monpass master`. `MINSUPPLIES` stayed at `1`: `ensure_minsupplies()` only appends `0` when the line is missing, and the Docker entrypoint, `vm/nut-vm.sh:579` and `scripts/setup.sh:457` all write `1`. |
| Set the power value to 0 from NutWatch | Pass (API) | `PUT /api/upsmon/config` → `MONITOR remoteups@localhost 0 …`; after `restart-monitor` upsmon logs `remoteups@localhost (monitoring only)`. Survived editing the UPS (`PUT /api/ups/remoteups` + `restart-all` + driver restart). |

### Shutdown behavior (local UPS at power value 1 set to `OB LB`, remote UPS `OL`)

Each case started from a clean state: upsmon stopped, `/tmp/shutdown-called` and
`/etc/killpower` removed, `upsd` restarted (clears FSD), upsmon started.

| Remote power value | MINSUPPLIES | SHUTDOWNCMD called? | Evidence |
|---|---|---|---|
| 1 | 1 | **No** | After 45 s no file, no `/etc/killpower`; log only `on battery`, `battery is low`. |
| 0 | 1 | **Yes**, 12 s after OB LB | File written; `/etc/killpower` created; `Executing automatic power-fail shutdown`. |
| 1 | 0 | No | Same as the first row. |
| 0 | 0 | No | Same as the first row. |

**Consequence:** with what NutWatch writes today (power 1, MINSUPPLIES 1), a
host using the workaround **does not shut down when its own UPS goes critical**
as long as the remote UPS is on line power. upsmon counts the remote UPS as a
supply that powers this host. A UPS that only feeds another machine must have
power value 0.

### Other observations

- In the shutdown case upsmon also set FSD on the local repeater
  (`remoteups` → `FSD OL`), because `add_ups()` copied the `master` role from
  the first `MONITOR` line. The real `remoteups@nut-remote` stayed `OL`: FSD is
  not forwarded to the remote server. Harmless, but a remote UPS should be
  monitored as `secondary`/`slave`.
- In the container, SHUTDOWNCMD repeated every ~6 s: nothing actually powers
  off, upsmon exits after running it, supervisord restarts it and the new
  instance sees FSD again. On a real host this doesn't happen.
- `PUT /api/upsmon/config` rewrites the whole file: lines are reordered,
  `POWERDOWNFLAG` gets quoted, and anything the parser doesn't model (comments,
  unknown directives, unparsed `MONITOR` lines) is dropped.

### Not tested

- Clicking through the UI in a browser.
- `upscmd` / `upsrw` through the repeater.
- A remote `upsd` that requires authentication for reads, or TLS.
- The `NOCOMM` event (`NOCOMMWARNTIME 300`) and outages longer than ~75 s.
- Network-attached UPSes (`snmp-ups`, `netxml-ups`).

---

## Part 2 — Bugs to fix first

Found during the test. They affect today's workaround and would get in the way
of Phase 1, so they should be fixed first, each in its own PR.

| # | Where | Problem | Evidence | Fix direction |
|---|-------|---------|----------|---------------|
| 1 | `src/backend/services/ups.py:113-114` | `add_ups()` always writes power value `1` and copies the role of the first `MONITOR` line. For a UPS that doesn't power this host, that blocks the local shutdown. | Shutdown table, first row | Accept an optional `power` (and `role`) in `POST /api/ups`; default to `0` when the UPS is a repeater (`driver == "dummy-ups"` and `port` contains `@`). Show the field in `UpsModal` with an explanation. |
| 2 | `src/backend/routes/ups.py:33-34` | `POST /api/ups` restarts the driver and `upsd` but not upsmon, though `add_ups()` just added a `MONITOR` line. AGENTS.md says these routes call `restart_all()`. | upsmon had no session on the new UPS until `restart-all` | Call `restart_all()` so upsmon restarts too, as AGENTS.md already describes. Without it, any direct API client leaves the new UPS unmonitored; the UI's restart prompt only covers users who click it. |
| 3 | `src/frontend/src/components/Notifications.tsx:154` | `parseInt(...) \|\| 1` turns `MINSUPPLIES 0` into `1`; it can't be set to 0 from the UI. The API accepts 0. | Same expression in the served bundle: `minsupplies:parseInt(String(g.minsupplies),10)\|\|1` | Use `Number.isNaN(v) ? 1 : v`. |
| 4 | `src/backend/parsers/monitor.py:7` | `MONITOR_RE` only accepts `master\|slave`. A line written with NUT 2.8's `primary`/`secondary` isn't parsed, doesn't show in Notifications, and is **silently deleted** when Notifications is saved. | A `MONITOR ghost@otherhost 0 monuser monpass primary` line: 1 before the save, 0 after | Accept `primary\|secondary\|master\|slave`, keep the keyword as written, and offer the new names in the UI (`ROLES`). |
| 5 | `src/backend/services/ups.py:56`, `src/backend/utils.py:94` | When data is stale (remote down), detail returns "is the driver running?", which is misleading; `upsc`'s `Error: Data stale` is discarded. | Detail body during the outage | Return `upsc`'s stderr and distinguish stale / unreachable / unknown UPS. Part of Phase 1's error states. |

### Related findings from reading the code (not runtime-tested)

- **Viewers can read NUT passwords.** `GET /api/config/<filename>`
  (`src/backend/routes/system.py:23-24`) only requires `require_auth`, and
  `ALLOWED_CONFIGS` (`src/backend/config.py:6`) includes `upsd.users` and
  `upsmon.conf`. `GET /api/upsmon/config` (`src/backend/routes/upsmon.py:9-10`)
  returns each `MONITOR` password. Phase 1 will put remote credentials in
  `upsmon.conf`, so this should be closed before it (admin-only, or mask the
  passwords for viewers).
- **Remote `MONITOR` lines can't be saved from Notifications.**
  `put_upsmon_config()` (`src/backend/services/upsmon.py:97`) rejects any
  monitor whose `upsname` isn't in the local `ups.conf`, regardless of its
  host, and the UI's UPS-name field is a select of local UPSes only.
- **`MONITOR` lines are keyed by UPS name only.** `remove_monitor_line()`
  (`src/backend/parsers/monitor.py:29-36`) and the duplicate check in
  `add_ups()` (`src/backend/services/ups.py:99`) compare `upsname` alone, so a
  local `ups` and a remote `ups@nas` would collide.

---

## Part 3 — Design for remote NUT servers (Phase 1)

### 3.1 Concepts and UPS identity

- A **local UPS** has a section in the local `ups.conf`; its driver runs here.
  Repeaters (`dummy-ups` with `name@host`) and network-attached UPSes
  (`snmp-ups`, `netxml-ups`) are local UPSes in this sense.
- A **remote UPS** is served by another `upsd`. NutWatch reads it directly
  from that server and never runs a driver for it.

Every UPS gets a canonical **UPS id** in NUT's own syntax:

| UPS | Id |
|-----|----|
| Local | `<name>` (unchanged, so existing data keeps working) |
| Remote, default port | `<name>@<host>` |
| Remote, other port | `<name>@<host>:<port>` |

Rules:

- `host` is always written in one canonical form:
  - a hostname, lower-cased;
  - an IPv4 address in dotted-decimal form;
  - an IPv6 address in its RFC 5952 compressed form, lower-case, in brackets:
    `[2001:db8::1]`, never `[2001:0db8:0:0:0:0:0:1]`. That is what Python's
    `ipaddress.ip_address(addr).compressed` produces.

  Port 3493 is always omitted. `parse_ups_id()` and `format_ups_id()` always
  produce this form, so equivalent spellings of the same address give one id
  and one UPS has exactly one id.
- **Local endpoints** are the loopback address/port pairs the local `upsd`
  actually listens on, taken from every `LISTEN` line in `upsd.conf`:
  - `127.0.0.1` and `::1` cover themselves.
  - `0.0.0.0` covers `127.0.0.1`, `::` covers `::1`, and `LISTEN *` covers
    both.
  - A named address (`LISTEN localhost`) contributes **its port only, never
    an address**. `upsd` binds just one of the addresses a name resolves to
    (the first that binds) and warns when there are several (NUT release
    notes, #2012), so the configuration alone can't tell which one it is.
    Its port is a local port for the `localhost` rule below, but it adds no
    local endpoint.
  - The port defaults to 3493. The Docker entrypoint writes
    `LISTEN 0.0.0.0 <NUT_LISTEN_PORT>`.
  - With no `LISTEN` line, `upsd` binds `127.0.0.1` (and `::1` if built with
    IPv6) on 3493 (`upsd.conf(5)`).
- **A line's identity comes from configuration only**: the `LISTEN` lines
  above and the host and port written in the line. NutWatch never decides it
  by probing which listener answers when an event happens, so a line's id
  can't change while upsmon runs, whether a tunnel comes up or fails
  mid-session.
- An explicit loopback address (`127.0.0.1`, `[::1]`) is the local server only
  when that address and port are a local endpoint; then the id is the bare
  name.
- The name `localhost` on a **local port** (the port of any local endpoint,
  or of a named `LISTEN` line) is the local server; the id is the bare name.
  This keeps every existing install local: the `MONITOR` templates in
  `scripts/docker/entrypoint.sh:76`, `vm/nut-vm.sh:577` and
  `scripts/setup.sh:455` write `<ups>@localhost:<port>`, and `add_ups()`
  writes `<ups>@localhost`.
- An **omitted host** (`MONITOR ups 1 ...`, or `$UPSNAME=ups`) means
  `localhost` on port 3493, as in NUT (`upsmon.conf(5)`,
  `upscli_splitname(3)`), and follows the `localhost` rule.
- Any other loopback endpoint is a different server (a second `upsd`, or an
  SSH tunnel to a remote one), so it is treated as remote and keeps its host
  **exactly as written**, plus the port: `ups@localhost:3494`, or
  `ups@[::1]:3493` when `LISTEN` covers only `127.0.0.1`. Loopback spellings
  are not merged, because `127.0.0.1` and `::1` on the same port can reach
  different servers.
- **Not supported:** reaching another server through `localhost` on a local
  port, e.g. a tunnel on `[::1]:3493` while `upsd` listens only on
  `127.0.0.1:3493`. NutWatch treats every `localhost` line on a local port as
  local. Such a server must use a port the local `upsd` doesn't listen on, or
  be added with its explicit address. Deciding by connection instead (an
  earlier draft of this plan) made the id depend on whichever listener
  answered at event time: a tunnel coming up or failing would switch a line
  between local and remote mid-session and run the wrong UPS's hooks and WOL
  mappings.
- **Existing `@localhost` and host-less lines:** in Phase 1, NutWatch rewrites
  a `MONITOR` line that uses `localhost` or omits the host, on a local port,
  to the explicit local read target below (`ups@localhost:3493` and `ups` →
  `ups@127.0.0.1:3493` with the default config), once, when it upgrades.
  - One check runs at migration time only: if something answers on a
    loopback address that `localhost` resolves to but `LISTEN` doesn't cover,
    on that port, the line is left as it is and flagged in Notifications.
    That listener can't be the local `upsd`, and rewriting could move upsmon
    away from the server it reaches today.
  - The check is **best-effort**: it only sees listeners that answer. A
    tunnel on `[::1]:3493` that happens to be down during the upgrade isn't
    detected, so its line is rewritten to the local endpoint. That falls
    under the unsupported setup above (another server reached through
    `localhost` on a local port). The check doesn't flag every loopback
    address it can't confirm, because `0.0.0.0` doesn't cover `::1`, so that
    rule would flag every default Docker install.
  - A flagged line is **ambiguous**: its events may come from that other
    server, yet by the `localhost` rule it would get the local UPS's id.
    NutWatch records it in `/var/lib/nutwatch/ambiguous-monitors`. For a
    recorded line, `nutwatch-ups-id` returns no id, and `notifycmd.sh` runs
    no hook and no WOL dispatch, logging the skipped event to
    `/var/log/nut/notifycmd.log` instead. Dashboard, detail and history still
    read the local UPS through the local read target. The record is removed
    once the line is no longer ambiguous: the user replaces it with an
    explicit address in Notifications, or switches the `LISTEN` to a numeric
    address that settles which server the line reaches.
  - A port that only a named `LISTEN` line provides has no confirmed local
    address to rewrite to, so its lines are left unchanged and flagged too,
    with a suggestion to switch that `LISTEN` to a numeric address
    (`127.0.0.1` or `0.0.0.0`). These lines keep their local id and their
    hooks, because nothing else answers there for the migration check to
    find.
  - An **explicit loopback line** (`ups@127.0.0.1`, `ups@[::1]`) is flagged
    and **recorded as ambiguous** when a named `LISTEN` on its port could
    have bound its address and no numeric or wildcard `LISTEN` covers that
    address. This is decided **by address, not by port**: with
    `LISTEN 127.0.0.1 3493` and `LISTEN localhost 3493`, a `ups@[::1]` line
    is ambiguous even though a numeric line provides port 3493, because
    `localhost` may have bound `::1`. It may be monitoring the
    local UPS, if that is the address `upsd` bound, but the configuration
    can't confirm it. By the rules above it gets the remote id (e.g.
    `ups@[::1]`), so its hook file name would change after the upgrade
    and the local hook would silently stop running. Today's `notifycmd.sh`
    strips the host and runs `ups_<EVENT>.sh`. Recording it means its events
    are logged as skipped instead of disappearing, until the user switches
    the `LISTEN` to a numeric address or replaces the line. NutWatch doesn't
    probe listeners to resolve it, and there is no fallback to the
    bare-name hook (3.7).
  - Before rewriting, NutWatch backs up `upsmon.conf`; afterwards it restarts
    upsmon. The three install templates write the explicit target for new
    installs.
  - Both forms map to the same bare-name id, so the migration doesn't change
    any id: hooks, history and WOL mappings keep working before and after
    it.
- **Local read target:** NutWatch reads local UPSes at
  `<name>@<address>:<port>`, using the first local endpoint (`127.0.0.1`
  before `::1`), and writes the same target in the local `MONITOR` lines it
  creates. When the local port comes only from a named `LISTEN` line, there
  is no confirmed address, so reads and new `MONITOR` lines use
  `<name>@localhost:<port>`, the same host upsmon's lines use. Today
  NutWatch uses `<name>@localhost` (port 3493) for reads and `MONITOR` lines
  alike.
- This is the same form upsmon passes in `$UPSNAME` to `NOTIFYCMD` (as written
  in the `MONITOR` line; observed in the test: `remoteups@localhost`,
  `localups@localhost:3493`), so hooks can derive the id from `$UPSNAME`
  without a lookup table (see 3.7).
- Add a `UPS_ID_REGEX` in `config.py` next to `IDENTIFIER_REGEX`, plus a
  `parse_ups_id()` / `format_ups_id()` helper pair in `utils.py` used by every
  layer.

### 3.2 Where remote UPSes are stored

**Recommendation:** a NutWatch registry file plus `upsmon.conf`, with no
secrets in the registry.

- `/etc/nut/nutwatch-remote.json` (in `NUT_DIR`, next to `wol.json`;
  `root:nut 640`, written with `write_file()`), one entry per remote UPS:

  ```json
  {
    "ups": [
      {"name": "ups", "host": "nas.lan", "port": 3493, "desc": "NAS UPS"}
    ]
  }
  ```

- **Monitoring settings stay in `upsmon.conf`.** If the user wants
  notifications, hooks and WOL for a remote UPS, NutWatch writes
  `MONITOR ups@nas.lan 0 <user> <password> secondary`. The credentials are a
  `upsmon secondary` account on the remote server's `upsd.users`; they live
  only where NUT needs them, and the Notifications editor keeps working as the
  place to edit them.
- **Without credentials** the UPS is "view only": dashboard, detail and
  history work (reads need no login), but there are no upsmon events, so no
  hooks, no notifications and no WOL. The UI must say so.

Alternatives considered:

- *`upsmon.conf` only (each remote `MONITOR` line is a remote UPS).* No new
  file, but it forces credentials even for view-only, and it has nowhere to
  store a description.
- *SQLite (`/var/lib/nutwatch`).* Overkill for a short list, and it is config,
  not variable data (FHS split used by the history design).

### 3.3 Reading data

- Generalize `ups_variables(name)` / `ups_status(name)` in `utils.py` to take
  a UPS id (or name + host + port). The stored id of a local UPS stays the
  bare name, but reads go to the local read target from 3.1
  (`<name>@127.0.0.1:<port>` with the default config), not to
  `<name>@localhost`, which always means port 3493.
- **Timeouts and concurrency matter now.** `list_ups()` calls `upsc` once per
  UPS, serially, with a 5 s timeout, and the history collector uses 10 s. A
  remote host that drops packets makes each call wait its full timeout, which
  would stall the dashboard. Plan:
  - query all UPSes concurrently (`ThreadPoolExecutor`) with a short timeout
    (~3 s);
  - remember an unreachable host for a few seconds so one dead server costs
    one timeout per cycle, not one per UPS and per request.
- **Error states** (also fixes bug 5): keep `online`, `onbatt`, `offline`,
  `unknown`, and add `stale` (`Error: Data stale`: the server answers, its
  driver doesn't), `unreachable` (connection refused, timeout, DNS failure),
  and `unknown-ups` (`Error: Unknown UPS`). Return them in `GET /api/ups` and
  as structured errors from `/detail`.
- **Option to decide:** keep shelling out to `upsc`, or add a small NUT
  protocol client (`services/nutclient.py`: TCP 3493, `LIST VAR`, `LIST UPS`,
  `GET VAR`). The client gives exact error codes (`DATA-STALE`,
  `UNKNOWN-UPS`, `ACCESS-DENIED`), real timeouts, no process per request, and
  it is what the separate `upscmd`/`upsrw` feature needs to send credentials
  without putting them in `argv`. `upsc` gets STARTTLS for free if NUT was
  built with SSL. Recommendation: the protocol client, without TLS in the first
  version.

### 3.4 API

- `GET /api/ups` returns local and remote UPSes. New fields on every entry:
  `id`, `kind` (`"local"` / `"remote"`), `host`, `port`, `monitored` (has a
  `MONITOR` line).
- `/api/ups/<id>` routes accept the id (Flask's default converter matches
  anything except `/`, so `@` and `:` work; the frontend must
  `encodeURIComponent`). Validate with `UPS_ID_REGEX`.
- `POST /api/ups` with `kind: "remote"` takes `name`, `host`, `port`, `desc`,
  and an optional `monitor: {username, password, power}` (default power 0,
  role `secondary`). No driver start. Restart upsmon only when a `MONITOR`
  line was written.
- `PUT /api/ups/<id>` for remote: `desc`, and `monitor` changes. Changing the
  host or name changes the id; treat it as delete + add, and decide what
  happens to its history (see open questions).
- `DELETE /api/ups/<id>` for remote: remove the registry entry, its `MONITOR`
  line (matched by UPS id, so name, host **and** port), hooks and WOL
  mappings. No driver stop.
- `POST /api/remote/discover` with `{host, port}` runs `LIST UPS` (`upsc -l`)
  and returns the UPS names and descriptions, so the UI can offer "pick UPSes
  from this server".
- `/api/driver/<name>/<action>` refuses remote ids with 400.

### 3.5 UI

- **UPS Devices**: the "Add UPS" modal gets a type choice: *Local driver*
  (today's form) or *Remote NUT server* (host, port, "Find UPSes" →
  checkboxes, description, and an optional "Monitor with upsmon" section with
  user/password/power value).
- **UpsCard**: no "Start driver" / "Stop driver" for remote UPSes
  (`UpsCard.tsx:53-54`); show `ups@host` and the error state
  (stale / unreachable).
- **Dashboard and detail**: no changes beyond using the id and showing the new
  states.
- **Notifications**: the `MONITOR` table lists remote lines too, with the host
  derived from the UPS; new rows default to power 0 and `secondary` for remote
  UPSes. Show a warning when a remote UPS has a power value > 0, explaining the
  shutdown consequence from Part 1.
- **Hooks, History, WOL**: pass the id instead of the name.
- `types.ts`: `UpsDevice` gains `id`, `kind`, `host`, `port`, `monitored`.

### 3.6 Notifications (`MONITOR`) and shutdown safety

- Remote `MONITOR` lines: `MONITOR <name>@<host>[:<port>] <power> <user> <password> secondary`.
- **Default power value 0** for remote UPSes and repeaters (bug 1). Power > 0
  only if that UPS really feeds this host, which is rare. The UI explains it.
- Role `secondary` (`slave` in pre-2.8 syntax): this host doesn't control the
  remote UPS and must not set FSD on it.
- Fix the related gaps from Part 2: match `MONITOR` lines by their
  normalized UPS id (name, host **and** port) everywhere: duplicate checks,
  edits and deletes. `ups@nas` and `ups@nas:3494` can be two different
  servers, and changing one line must never touch the other. Also accept
  `primary`/`secondary`, and let `put_upsmon_config()` accept remote UPSes
  from the registry.
- **`MINSUPPLIES` must match what powers this host.** upsmon starts the
  shutdown sequence when the power value of the healthy UPSes drops below
  `MINSUPPLIES` (`upsmon(8)`):
  - **No monitored UPS powers this host** (every power value is 0, e.g. a host
    that only monitors remote UPSes): `MINSUPPLIES` must be `0`. NutWatch sets
    it when it adds the first such `MONITOR` line, after telling the user, and
    refuses to save `upsmon.conf` with a power-value sum of 0 and
    `MINSUPPLIES` above 0. `upsmon.conf(5)` says `MINSUPPLIES` "may be '0' if
    this system is only monitoring other NUT servers".
  - **At least one monitored UPS powers this host**: `MINSUPPLIES` must be at
    least 1 and no more than the sum of the power values. With `0`, upsmon
    never shuts this host down; Part 1's shutdown table shows it. NutWatch
    refuses to save a sum below `MINSUPPLIES`.
  - Setting `0` from the UI depends on bug 3 (Part 2), which turns `0` into
    `1`.

### 3.7 Hooks and `notifycmd.sh`

- Today `notifycmd.sh` strips everything after `@` (`${UPSNAME%%@*}`) and
  looks for `notify.d/<name>_<EVENT>.sh`. Two servers with a `ups` would share
  hooks.
- New rule, implemented once in Python (the 3.1 helpers, also used by
  `services/hooks.py`). `notifycmd.sh` gets the id from a small helper,
  `nutwatch-ups-id "$UPSNAME"`, installed like `nutwatch-wol-dispatch`, so the
  `LISTEN` parsing isn't duplicated in bash:
  1. Normalize `$UPSNAME` to the UPS id with the 3.1 rules, from
     configuration only (no connection attempts): split it into name, host
     and port (default 3493). A local endpoint, or `localhost` (or no host)
     on a local port, gives the bare name. Otherwise the id keeps the host in
     its canonical form and the port unless it is 3493. A line recorded as
     ambiguous during migration (3.1) gives no id: no hook and no WOL
     dispatch run, and the skipped event is logged.
  2. File name: the id with every character outside `[A-Za-z0-9._@-]`
     replaced by `_`, then `_<EVENT>.sh`. Local hooks keep their current
     names, so nothing has to migrate. That includes UPSes whose `MONITOR`
     line still says `@localhost` or has no host (3.1).
  There is deliberately no fallback from a missing `<id>_<EVENT>.sh` to the
  bare-name hook: it would run a local UPS's hook for a different server with
  the same UPS name (for example a tunnel on `[::1]`).
- Pass the id (not the bare name) to `nutwatch-wol-dispatch`.
- **Rollout of the new `notifycmd.sh`** (see AGENTS.md "Foreign or edited
  `notifycmd.sh`"):
  - `scripts/setup.sh`: add the sha256 of the current shipped script to
    `NOTIFYCMD_KNOWN_SHA256` so old installs get the new one silently;
    `tests/test_setup_notifycmd.py` enforces the hash rules.
  - `vm/nut-vm.sh` embeds its own copy (~line 619); update it in step and add
    its hash.
  - **Docker**: `scripts/docker/entrypoint.sh:111` only copies `notifycmd.sh`
    when it is missing, and `/etc/nut` is a persistent volume, so existing
    Docker installs would keep the old script forever. The entrypoint needs the
    same "replace if it's a known NutWatch version" logic.

### 3.8 History

- Store the UPS id in `snapshots.ups_name`. Local rows already hold bare
  names, so no migration is needed.
- `/api/history/<id>` and `/api/history/<id>/variables` take the id.
- The collector polls remote UPSes with the concurrency and timeouts of 3.3.
  An unreachable UPS records nothing for that cycle (current behavior, seen in
  the test as gaps).

### 3.9 Wake-on-LAN

- Mappings in `wol-events.json` store the UPS id in their `ups` field.
  `cleanup_for_ups(id)` and `dispatch(id, event)` use it.
- WOL events for a remote UPS need a `MONITOR` line (no upsmon event, no
  dispatch). The WOL UI should only offer monitored UPSes for event mappings.

### 3.10 Security

- Adding a remote server is admin-only, like adding a UPS today.
- Validate host (hostname / IPv4 / bracketed IPv6, no spaces, no leading
  `-`) and port (1–65535) before they reach a config file or a command line.
- Never return `MONITOR` passwords to viewers (see Part 2). Consider masking
  them for admins too, with "leave empty to keep" semantics.
- Don't log passwords. Pass them to NUT over the protocol, not in `argv`.

### 3.11 Docker, VM and standalone installs

- The Docker compose file uses `network_mode: host`, so LAN hosts are
  reachable. With bridge networking, remote hosts are reachable by IP; a
  `.lan` name depends on the host's DNS.
- The VM template and `setup.sh` need the new `notifycmd.sh` (3.7); otherwise
  nothing install-specific.

---

## Part 4 — Scan for NUT servers (Phase 2)

- `scan_ups()` runs `nut-scanner -U` (USB only). Add a network scan type:
  `nut-scanner -O -m <cidr> -t <timeout>` finds `upsd` servers. Its output is
  already in repeater form (`driver = "dummy-ups"`, `port = "ups@host"`), so
  `parse_nut_scanner_output()` can turn those entries into "add as remote UPS"
  suggestions instead of `dummy-ups` drivers.
- Default the range to the local subnet; `services/wol.py:_get_local_subnet()`
  already computes it.
- A /24 can take a while: run the scan in a background thread with a job id
  and a polling endpoint, or cap the timeout and range.
- Verify the flags against the installed `nut-scanner(8)`: they were checked
  against the NUT 2.8.5 docs (`-O/--oldnut_scan`, `-S/--snmp_scan`,
  `-s/--start_ip`, `-e/--end_ip`, `-m` CIDR, `-t` timeout), and the target is
  2.8.1.

## Part 5 — Network-attached UPSes (Phase 3)

- From NUT's point of view these are **local** UPSes: the driver
  (`snmp-ups`, `netxml-ups`) runs here and talks to the card at
  `port = <ip or url>`. They probably already work through today's Add UPS
  form (driver + port + extra directives such as `community`, `snmp_version`,
  `mibs`), but this has **not been tested**.
- Work needed:
  - **Scan**: `nut-scanner -S` (SNMP) and the XML/HTTP scan with an IP range.
  - **UI presets**: a driver dropdown that shows the right fields per driver
    (SNMP v1/v2c community; SNMPv3 `secLevel`, `secName`, `authPassword`,
    `privPassword`, protocols).
  - **Secrets**: SNMPv3 passwords end up in `ups.conf` directives, which
    `GET /api/ups` returns as-is. Mask them in API responses.
  - Driver controls stay; the `user = root` the entrypoint writes for USB is
    not needed.

## Part 6 — `upscmd` / `upsrw` (separate feature)

Not supported today even for local UPSes. Sketch, to be designed in its own
document:

- `GET /api/ups/<id>/commands` (`LIST CMD`) and
  `POST /api/ups/<id>/commands/<cmd>` (admin only).
- `GET /api/ups/<id>/rw` (`LIST RW`) and `PUT /api/ups/<id>/rw/<var>`
  (admin only).
- Credentials: an account with `instcmds` / `actions = SET`. Local: the
  entrypoint already creates `admin` with `actions = SET` and
  `instcmds = ALL`; NutWatch needs to know which account to use. Remote: a
  per-server credential that is stored readable by root only and never
  returned by the API.
- Confirmation for dangerous commands (`load.off`, `shutdown.*`,
  `beeper.disable`), and an audit log entry per command.
- Not tested: whether a `dummy-ups` repeater forwards commands and writes to
  the remote server.

---

## Part 7 — Testing plan

- **Unit tests** (`src/backend/tests/`):
  - UPS id parsing and formatting, including default-port normalization and
    canonical IPv6: `ups@[2001:0db8:0:0:0:0:0:1]` and `ups@[2001:DB8::1]` both
    give `ups@[2001:db8::1]`.
  - `MONITOR` parsing with `primary/secondary/master/slave`, and matching by
    UPS id: `ups@nas` and `ups@nas:3494` stay separate.
  - Local endpoints from `upsd.conf`: no `LISTEN` line, `0.0.0.0`, `::`,
    `*`, a single loopback address, several `LISTEN` lines, non-default ports.
  - Loopback ids: `ups@127.0.0.1:<local port>` → `ups`;
    `ups@127.0.0.1:3494` stays as is; with only `LISTEN 127.0.0.1`,
    `ups@[::1]:3493` stays remote and distinct from `ups`.
  - `localhost`: with `LISTEN 0.0.0.0 3493`, `ups@localhost:3493` → `ups`;
    with no local endpoint on the port, `ups@localhost:3494` stays remote. An
    omitted host behaves like `localhost:3493`. The id doesn't change when a
    listener on `[::1]:3493` appears or disappears.
  - Migration of existing `@localhost` and host-less `MONITOR` lines:
    rewritten to the explicit local target; left as is and flagged when
    something answers on an uncovered loopback address at that port. A
    flagged line's events run no hook and no WOL dispatch and are logged as
    skipped, until it is replaced with an explicit address. Backup written;
    remote lines untouched; ids unchanged; idempotent on a second run.
  - `MINSUPPLIES`: set to 0 when the first monitoring-only line is added on a
    host with no powered UPS; saves with a power-value sum below
    `MINSUPPLIES` are rejected.
  - The local read target follows the `LISTEN` port (e.g. 3494).
  - Named `LISTEN localhost 3493` with `localhost` resolving to `::1` and
    `127.0.0.1`: no local endpoint address is derived; `ups@localhost:3493`
    → `ups`; reads use `ups@localhost:3493`; the migration leaves the line
    unchanged and flags it.
  - Same named `LISTEN`, existing `MONITOR ups@127.0.0.1` line: its id is
    `ups@127.0.0.1` (no local address is derived), and the migration flags it
    and records it as ambiguous. Its events run no hook (neither
    `ups@127.0.0.1_<EVENT>.sh` nor `ups_<EVENT>.sh`) and no WOL dispatch, and
    are logged as skipped. After switching to `LISTEN 127.0.0.1 3493`, the
    record is removed and the line maps to `ups` again. This differs from a
    `ups@127.0.0.1:3494` line, which is plainly remote and never flagged.
  - Mixed listeners, `LISTEN 127.0.0.1 3493` plus `LISTEN localhost 3493`:
    `ups@127.0.0.1:3493` → `ups`; `ups@[::1]:3493` is flagged and recorded as
    ambiguous (no hook, no WOL dispatch, logged as skipped).
  - The registry service: CRUD, and that deletion cleans up hooks, WOL and the
    `MONITOR` line.
  - `put_upsmon_config()` accepting remote monitors.
  - The hook file-name rule through `nutwatch-ups-id`, giving the same id as
    the backend for the same `$UPSNAME`, and `notifycmd.sh` hash rules.
- **Integration test**: turn the harness from the appendix into a script (or
  CI job) that starts both containers and checks the Part 1 results against
  the remote feature instead of the repeater. Key cases:
  - status and variables of a remote UPS;
  - OL→OB propagation and its hook;
  - remote server down → `unreachable`/`stale`, then recovery;
  - one dead server not stalling the dashboard;
  - the shutdown table: a remote UPS with power 0 must not prevent the local
    shutdown.
- **Frontend tests**: `UpsModal` remote mode, `UpsCard` without driver
  buttons, and the Notifications power-value warning.

## Part 8 — Implementation order

1. **Phase 0** (small, independent PRs):
   1. Bug 1: power value for new UPSes, default 0 for repeaters.
   2. Bug 2: restart upsmon after `POST /api/ups` (`restart_all()`).
   3. Bug 3: `MINSUPPLIES 0` from the UI.
   4. Bug 4: `primary`/`secondary` in `MONITOR` lines.
   5. Viewers reading NUT passwords (Part 2, related findings).
   6. README: document the `dummy-ups` workaround and the power-value 0 step.
2. **Phase 1**: identity helpers and `UPS_ID_REGEX` → registry service →
   data reading with concurrency, timeouts and error states (bug 5) → API →
   `MONITOR` lines matched by UPS id, migration of local
   `@localhost` and host-less lines and of the install templates (3.1), and
   remote support in `put_upsmon_config()` → hooks rule + `notifycmd.sh`
   rollout (setup.sh, VM, Docker) → history and WOL by id → UI → docs
   (README, AGENTS.md, this file) → integration test.
3. **Phase 2**: NUT server scan and discovery.
4. **Phase 3**: network-attached UPS presets, scans and secret masking.
5. **Separate**: `upscmd` / `upsrw`.

## Open questions

- Should a repeater-based UPS added before Phase 1 be offered a one-click
  migration to a native remote UPS? Its history is under its local name, and
  the remote id would be `name@host`.
- On deleting a remote UPS, or changing its host: keep its history, delete it,
  or ask?
- Protocol client vs. `upsc` (3.3): is TLS to remote servers needed in the
  first version?
- Should a remote server's UPS list refresh automatically (new UPSes on that
  server appear), or only through "Find UPSes"?
- Per-server credentials (one login for all UPSes of a server) or per-UPS
  (what `MONITOR` lines allow)? Per-server is simpler in the UI; per-UPS is
  what NUT supports.

---

## Appendix — Test harness

Everything ran in a temporary directory outside the repo, and all containers,
the network, the images and the anonymous volumes were removed afterwards.

### `nut-remote` image

`Dockerfile`:

```dockerfile
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends nut-server nut-client \
 && rm -rf /var/lib/apt/lists/* && rm -f /etc/nut/*.conf /etc/nut/upsd.users
COPY nut.conf ups.conf upsd.conf upsd.users remoteups.dev /etc/nut/
COPY start.sh /start.sh
RUN chmod +x /start.sh && chown -R root:nut /etc/nut && chmod 640 /etc/nut/* && chmod 664 /etc/nut/remoteups.dev \
 && mkdir -p /run/nut && chown nut:nut /run/nut
CMD ["/start.sh"]
```

`start.sh`. Removing the PID files matters: without it, `docker start` after a
stop finds the old `dummy-ups-remoteups.pid`, the driver kills whatever process
now has that PID, and the container dies.

```bash
#!/bin/bash
set -e
rm -f /run/nut/*.pid
upsdrvctl -u root start
exec upsd -F -u root
```

Config files:

```ini
# nut.conf
MODE=netserver

# ups.conf
[remoteups]
  driver = dummy-ups
  port = remoteups.dev
  desc = "Simulated remote UPS"
  pollinterval = 2

# upsd.conf
LISTEN 0.0.0.0 3493
MAXAGE 15

# upsd.users
[remotemon]
  password = remotepass
  upsmon secondary
```

`remoteups.dev`. `dummy-ups` picks `mode: dummy-once` for `.dev` files and
re-reads the file when its mtime changes: edits showed up in under 2 s.

```
ups.status: OL
battery.charge: 100
battery.runtime: 1800
ups.load: 23
input.voltage: 230.0
device.mfr: SimRemote
device.model: RemoteSim 1500
```

### Containers

```bash
docker network create nw62-net
docker build -t nw62-nut-remote:test <dir-with-files-above>
docker run -d --name nut-remote --hostname nut-remote --network nw62-net nw62-nut-remote:test

docker build -t nw62-nutwatch:test .          # from the repo root
docker run -d --name nutwatch --hostname nutwatch --network nw62-net \
  -e NUT_UPS_NAME=localups -e NUT_DRIVER=dummy-ups \
  -e NUT_ADMIN_PASS=adminpass -e NUT_MONITOR_PASS=monpass nw62-nutwatch:test
```

The entrypoint writes `port = auto` for `localups`. Create
`/etc/nut/localups.dev` in the container (same format as above), then point the
UPS at it through the API:
`PUT /api/ups/localups {"driver":"dummy-ups","port":"localups.dev","directives":{"pollinterval":"5","user":"root"}}`.

With no accounts NutWatch is open, so the API can be called from inside the
container (`docker exec nutwatch curl http://127.0.0.1:8081/...`) without
publishing a port.

### Useful checks

| What | Command (inside `nutwatch`) |
|------|-----------------------------|
| Which UPSes upsmon is monitoring | `upsc -c <ups>@localhost` (lists client IPs) |
| upsmon's view of power values | `grep "UPS:" /var/log/supervisor/upsmon.err` (upsmon logs to supervisord's stderr file, not syslog) |
| Stale / recovered data | `grep upsd /var/log/messages` |
| Hook and event log | `/var/log/nut/notifycmd.log` |
| Simulate a status change | `sed -i 's/^ups.status: .*/ups.status: OB LB/' /etc/nut/<ups>.dev` |
| Clean state between shutdown tests | `supervisorctl stop upsmon; rm -f /tmp/shutdown-called /etc/killpower; supervisorctl restart upsd; supervisorctl start upsmon` |
| Confirm upsmon loaded `SHUTDOWNCMD` | From a sidecar: `docker run --rm --pid container:nutwatch --cap-add SYS_PTRACE ...`, then search `/proc/<root upsmon pid>/mem` for the command string |
