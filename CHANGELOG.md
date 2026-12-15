# Changelog

CHANGELOG.md is the sole release-notes location for NetViz. Dedicated
per-version `RELEASE_NOTES_vX.Y.Z.md` files were used through v0.2.0 and are
kept in the repo root as a historical record; that practice was retired
starting with v0.3.0 in favor of this file. See [RELEASING.md](RELEASING.md)
for the release process.

## v1.2.1 — 2026-12-15

- Updated both development servers to Vite 6.4.6 for [CVE-2026-140097](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7).
  Developers should stop existing sessions, run `npm ci` in `desktop/frontend`
  and `web`, and restart on loopback.
- Updated the Go build toolchain to 1.27.5 and refreshed the desktop shell,
  authentication libraries, frontend build tools and test dependencies.
- Release builds now support uploading signed Windows archives and Linux
  archives to a draft for verification before publication.
- There are no changes to the probe protocol, database or enrollment keys.
  Scan only networks you own or have explicit permission to monitor.

## v1.2.0 — 2026-11-27

**Manage multiple sites in the NetViz console.** Register each scanner with a
site and its own key. Choose a probe to see its topology and latest report.
Devices without a usable MAC are scoped to their probe, so the same private IP
at two sites stays distinct.

- Assign a default company to a probe, or set a company for a specific device.
- Give AnchorDesk a read-only inventory key to import probes, observations, and
  company assignments. Existing shared-key probe feeds remain available.
- Rotate a probe key from the console. An existing scanner keeps its v1 report
  format when you switch its destination and key.
- Scan only networks and devices you own or have permission to monitor.

## v1.1.0 — 2026-09-29

**A redesigned desktop app and server UI.** Both frontends now share one design
system and component kit (`ui/`), built on MUI with light and dark themes that
follow the system (or a choice in Settings). No wire contract, CLI flag, file
format or SQLite schema changes.

- **Workspaces instead of tabs.** The desktop sidebar has Network, History,
  Probe and Settings. Network holds three views of one scan — Devices, Groups
  and Topology — that share one search and one selected device.
- **A 3D topology map** (three.js) replaces the hierarchy view and the server's
  canvas map: the gateway at the center, each device type as its own cluster,
  device height showing open ports, change halos from monitor mode, orbit/zoom,
  double-click to fly to a device, keyboard navigation with screen-reader
  announcements, and a flat 2D map when WebGL isn't available or preferred. The
  3D code loads only when the map is opened.
- **One primary action per screen.** The scan button names the range it will
  scan and becomes Cancel while running; occasional actions (open, save, export,
  scan ports, show silent addresses) moved under More. Status shows once.
- **The range starts on your network.** The desktop app detects the private
  networks this PC is on (`DetectNetworks`) and pre-fills the first one.
- **The probe keeps its own range.** Setting up a probe no longer overwrites
  the scan range on the Network page. Setup checks list what's missing, each
  with its fix, and install/uninstall/update go through a confirmation that
  lists exactly what will change.
- **Clearer states.** Loading, empty and error states everywhere; errors lead
  with a plain sentence and keep the original text under Details; device
  history failures are shown instead of swallowed; one failure no longer clears
  another area's error.
- **Device details** are one panel for every view, with "Copy details" for
  pasting into a ticket.
- **Window** opens at 1280×800 (minimum 960×640), with a title bar and startup
  background that match the system theme.
- **UI validation in CI** (company standard STD-008): every view is captured in
  light and dark, at laptop and minimum window sizes (plus phone width for the
  server UI), failing on horizontal overflow, browser errors, or a blank 3D map;
  the 2D fallback and a synthetic `/22` are checked too. Unit tests cover the
  shared kit, and CI fails if the committed server build doesn't match its
  source.

## v1.0.0 — 2026-09-20

The first signed release: v0.9.5 plus trust. The feature set is the frozen
v0.9 set; the wire contract, CLI flags, file formats and SQLite schema follow
the semver policy in the README from this release on.

**Windows binaries are signed.** `netviz.exe`, `netviz-cli.exe`,
`netviz-server.exe` and `netviz-probe.exe` in the Windows archive carry an
Authenticode signature with an RFC 3161 timestamp. Releases through v0.9.5 are
unsigned. Verify a download with `scripts/verify-signature.ps1`.

**macOS has no prebuilt archive in this release.** No macOS runner is
available; macOS builds from source, and signed/notarized macOS archives are
deferred. Linux and Windows archives ship as before.

Added:

- Windows code signing in the release workflow. The `build-windows` job
  Authenticode-signs `netviz.exe`, `netviz-cli.exe`, `netviz-server.exe` and
  `netviz-probe.exe` with Azure Artifact Signing before staging the archive, and
  fails rather than publish a Windows release it could not sign. Takes effect
  with v1.0.0; releases through v0.9.5 are unsigned.
- A `Signing check` workflow that builds, signs and verifies the Windows
  executables without publishing anything, and `scripts/verify-signature.ps1` for
  checking a signature with nothing installed but Windows.

- A `Release guard` workflow that verifies the assets on a published release and
  moves the release back to draft if any Windows executable is unsigned,
  untimestamped or signed by the wrong publisher, or the Windows archive is
  missing or does not match its `.sha256`.

Changed:

- `RELEASING.md` documents the signing setup, the Azure CLI the Windows runner
  now needs, and that the `deploy/Dockerfile.release` fallback cannot produce a
  signed Windows archive.
- The release workflow builds the Linux archive only; the macOS matrix entry is
  gone from the release and desktop workflows. The Linux desktop build passes
  `-tags webkit2_41`, so it builds against WebKitGTK 4.1 (Debian 13, Ubuntu
  24.04+) and needs `libwebkit2gtk-4.1` at run time.

## v0.9.5 — 2026-07-10

Release-readiness pass for the v0.9 desktop build.

Added:

- Branded desktop icon staging: Wails now has tracked `appicon.png` and
  Windows `icon.ico` assets so release builds embed the NetViz icon by
  default.
- CLI regression tests for the `-ports` flag: parsing, duplicate handling,
  limit enforcement, usage text, and TCP range validation.

Changed:

- Windows release archives now put `netviz.exe` at the top level, with CLI,
  server, and probe helpers in `bin/`, so users do not have to dig through a
  `desktop/` folder to start the app.
- Linux/macOS release archives follow the same intent: the desktop app sits at
  the package root and helper tools live in `bin/`.
- The desktop updater can extract the new root-level app layout while still
  accepting older `desktop/` archives.
- Release docs, README, and the GitHub Pages download copy now describe the
  new archive layout.

Fixed:

- The Ports toolbar dropdown shared a CSS class with the device detail "Open
  ports" panel, causing the detail panel to overlap the tab bar after a row was
  selected. The dropdown styles are now scoped to the toolbar menu.
- History run actions could be visually present but unclickable after an A/B
  comparison because the diff panel overlapped the run row. Run rows now stay
  inside their grid column.

## v0.9.4 — 2026-07-09

UX and engineering pass over the desktop app and CLI.

Added:

- Table view: sortable columns (numeric IP order, port count, dates) and a
  text filter across IP, hostname, MAC, vendor, device type, state, and
  ports, with a match counter.
- Table rows are clickable (mouse or keyboard): selecting a row opens the
  same device detail panel — ports, enrichment, per-device history — that
  the Graph and Hierarchy views already had.
- Monitor interval control (15s/30s/1m/5m) next to the Monitor button; the
  choice persists across restarts, as does the last-used CIDR.
- The server web UI's device table gained the same column sorting and text
  filter as the desktop table.
- Live CIDR validation in the toolbar: an invalid CIDR marks the field and
  disables Start Scan/Monitor instead of erroring after the click.
- A progress bar in the status strip while a scan is running.
- `netviz-cli version` and `netviz-cli help` (unknown usage now points at
  help instead of failing with only "CIDR is required").
- Port selection: a Ports menu in the toolbar toggles the default LAN ports
  and accepts extra ports (max 64 per scan, persisted); the CLI gained a
  matching `-ports 22,80,443` flag. Scans stay constrained — this is a
  bounded picker, not an arbitrary sweep.
- History management: any two stored runs can be compared (pick A and B in
  the runs list), and runs can be deleted with a confirm step.

Changed:

- Timestamps no longer drop the date: a device first seen last week reads
  "Jul 2 9:12 AM", not a bare time that looks like this morning.
- "Show checked-only" is now "Show unresponsive"; the status strip says
  "N unresponsive hidden" and the idle state reads "idle".
- Exports and saved history sort addresses numerically (10.0.0.2 before
  10.0.0.10) via a shared `model.LessIP` helper.

Changed (internal):

- Errors now stack as individually dismissible alerts instead of a single
  slot where each new error silently replaced the previous one.
- Scan event handling no longer nests state updates inside a React updater
  (StrictMode-safe), tracking previous observations in a ref instead.

Fixed:

- Disabled primary buttons (e.g. "Install and Restart" before a download)
  kept their full-strength blue and looked clickable; they now render muted.
- The storage layer ordered a run's hosts by textual IP, so the server web
  UI and diffs listed 10.0.0.10 before 10.0.0.2; it now sorts numerically.
- The app shell used a fixed grid template, so with the update banner plus
  an error visible the main view could lose its flexible row; the shell is
  now a column flexbox.

## v0.9.3 — 2026-07-02

Documentation sync for the v0.9 series.

Changed:

- PROBE_DEPLOYMENT.md now documents both probe backends explicitly: an
  AnchorDesk instance or a self-hosted `netviz-server`, same wire contract,
  differing only in URL and key.
- README and the GitHub Pages site mark the v0.9.x series (SSO, stability
  freeze, self-contained updates, console-flash fix) as current, with
  v1.0.0 gated on signed/notarized builds.

## v0.9.2 — 2026-07-02

Fixed:

- The black console window that flashed at every scan start (and kept
  flashing during scans) on Windows. The scanner's ARP-cache reads and the
  desktop's probe/updater child processes now run with CREATE_NO_WINDOW, so
  GUI users never see console flashes from subprocesses.
- ARP cache refresh eased from 350ms to 1s, cutting subprocess churn during
  scans without hurting enrichment freshness.

## v0.9.1 — 2026-07-02

Added:

- Self-contained update finalizer: Install and Restart now launches the
  staged new binary in `-apply-update` mode, which waits for the old
  process to release the executable, swaps it in with a `.old` backup, and
  relaunches — pure Go on every platform, no cmd/tasklist helper scripts.
  Leftover `.old`/`.new` files are cleaned up on the next normal start.
- GitHub Pages site refreshed for the v0.9 era: probe and server section
  (Docker, web network map, `?demo`, OIDC SSO), IEEE OUI vendor
  identification, per-device history, built-in updates, and the current
  roadmap through v1.0.0.

## v0.9.0 — 2026-07-02

Server SSO and the stability freeze. This is the release candidate feature
set for 1.0.0 — what remains for the major version is code signing,
notarization, and final validation, not features.

Added:

- OIDC sign-in for the server web UI and read APIs: standard Authorization
  Code + PKCE against any OIDC identity provider (Entra ID, Google,
  Keycloak, Authentik). Configure with `-oidc-issuer`, `-oidc-client-id`,
  `-public-url`, and `NETVIZ_OIDC_CLIENT_SECRET`; register
  `<public-url>/auth/callback` with the IdP.
- HMAC-signed session cookies (HttpOnly, SameSite=Lax, Secure over https,
  12h expiry). Set `NETVIZ_SESSION_SECRET` to keep sessions across
  restarts. `/auth/logout` signs out; `/api/me` reports identity and the
  web UI shows the signed-in user.
- Deny-by-default routing when OIDC is configured: unauthenticated API
  calls get 401, page loads redirect to sign-in; only `/healthz`, the
  key-authed probe endpoints, and the auth flow itself stay open. Without
  an issuer the server runs in trusted-LAN mode and logs that loudly.
- Full sign-in round-trip test against an in-process OIDC issuer with
  RSA-signed id_tokens: discovery, PKCE, state validation, token exchange,
  JWKS verification, session issuance, and bad-state rejection.
- SECURITY.md: security posture, component threat models (probe, server,
  desktop), key rotation guidance, and the frozen v1 wire contract.
- README compatibility and semver policy: what v1.0.0 guarantees (wire
  contract, CLI flags, file formats, history schema migration) and what it
  does not (internal Go packages).
- Compose file passes through the OIDC environment.

Notes:

- SAML2 is deferred until a real deployment needs it; the auth layer is
  provider-agnostic OIDC.
- Sessions use a per-boot secret when `NETVIZ_SESSION_SECRET` is unset,
  which signs everyone out on server restart.

## v0.4.0 — 2026-07-02

Polish and hardening: real vendor coverage, useful per-device history, a
finished updater, and friendlier visuals.

Added:

- Vendor enrichment now falls back to an embedded snapshot of the full IEEE
  OUI registry (~40k prefixes, `internal/oui`) when the curated short-name
  table misses. Classifier learned more vendors (MikroTik, Juniper, Aruba,
  Fortinet, HP Inc, Lexmark, Kyocera).
- Per-device history in the desktop detail panel: the last 25 stored
  observations of the selected device (status, ports, time range) straight
  from local SQLite history.
- Monitor-mode history coalescing: a scan whose host state is identical to
  the previous run extends that run instead of inserting a new one, so
  monitor mode records state changes rather than thousands of identical
  runs per day. Local history is also pruned to the newest 200 runs.
- Updater in-place install: Install and Restart extracts the desktop binary
  from the verified archive and swaps it in (on Windows via a helper that
  waits for exit, swaps, and relaunches; on Linux an immediate rename). The
  previous binary is kept alongside as a `.old` backup.
- Emoji device icons in the desktop hierarchy circles, legends, group
  headers, and the detail panel (🌐 💻 🐧 🍎 🖨️ 🎥 🖥️), with letter initials
  kept for unknown devices.
- A living release checklist in RELEASING.md.

Notes:

- Windows code signing and macOS notarization remain open and are tracked as
  a 1.0.0 gate — they need certificates, not code.
- The OUI snapshot adds ~380KB to binaries; regenerate it from the IEEE
  registry when refreshing.

## v0.3.0 — 2026-07-02

Adds single-tenant server ingest and a real web UI. A `netviz-probe` can now
push to a self-hosted `netviz-server` using the exact same wire contract it
uses for AnchorDesk — change the URL and key, nothing else.

Added:

- Server ingest: `POST /probe/devices` and `POST /probe/heartbeat` implement
  the v1 probe contract with `X-Probe-Key` auth. Ingest is deny-by-default:
  without `-ingest-key`/`NETVIZ_INGEST_KEY` the endpoints answer 503.
- Each device push is stored as a scan run with host observations in the
  shared SQLite store (`-db`, default `netviz-server.db`); retention pruning
  keeps the newest 500 runs.
- `GET /api/state` returns the latest run, its devices, and the most recent
  probe heartbeat; `GET /api/scans` lists stored runs.
- Embedded web UI (React, served from the binary): stat tiles, probe
  heartbeat freshness badge, sortable-density device table, and an
  interactive canvas network map — devices cluster by type around the LAN
  hub in a phyllotaxis layout with bundled curved edges, live-device glow,
  hover tooltips, click-to-inspect details, wheel zoom, drag pan, and a
  clickable category legend. Add `?demo` to the URL to preview the map with
  generated sample data.
- The map reuses the desktop's CVD-validated device-type palette; offline
  devices render as hollow rings so state never rides on color alone, and
  `prefers-reduced-motion` disables the ambient animation.
- Docker image now persists to a `/data` volume and the compose file wires
  `NETVIZ_INGEST_KEY`; the image publishes to
  `ghcr.io/spillers-technology/netviz` on release tags.
- `make build-web` rebuilds the web UI into `internal/server/webdist`
  (committed, so `go build` and the Docker build never need node).
- Storage: `PruneScanRuns` retention helper with tests.
- Meet-in-the-middle contract test drives the real probe client against the
  server: devices created on first push, updated on re-push, no duplicates.

Notes:

- The web UI has no sign-in yet; run the server on a trusted network. SSO
  (OIDC first-class) lands in v0.9.0 and is required before 1.0.0.
- Multi-tenancy is out of scope permanently — AnchorDesk owns tenancy.

## v0.2.0 — 2026-07-02

Added:

- Desktop Probe tab for provisioning `netviz-probe` from the GUI. The tab uses
  the current desktop CIDR, AnchorDesk URL/key, interval, and selected probe
  binary to either install/start the persistent service or send one foreground
  `-once` push.
- GUI service controls for `netviz-probe status`, `start`, `stop`, `restart`,
  and `uninstall`.
- Probe binary auto-detection next to the desktop app, plus a file picker for
  release layouts where the probe binary lives somewhere else.
- Shared probe config file support through `netviz-probe -config`. GUI
  provisioning writes the system-level config file, opens back to that existing
  config, and installs the service as `run -config <path>` so repeated
  provisioning converges on the same service definition.
- Running probes re-read the config file before each scan cycle, so GUI edits
  take effect without manually restarting the service.
- Desktop Update tab and startup update check. The app checks GitHub Releases,
  prompts only when an update is available, downloads the matching platform
  archive on request, verifies the release `.sha256` checksum when present, and
  stages the file in the user's NetViz update cache.
- Shared `internal/version` package so the desktop updater and probe heartbeat
  report the same release version.
- Desktop visual contrast pass with stronger borders, darker secondary text,
  clearer selected states, and more legible graph/hierarchy outlines.

Notes:

- The persistent GUI path stores the AnchorDesk URL/key in a service-readable
  config file instead of service command-line arguments. Treat that host and
  config file as credential-bearing infrastructure.
- Service install/start/stop/uninstall still rely on the host OS service
  manager and may require Administrator/root elevation.
- Legacy services installed only with command-line/env configuration cannot be
  fully reverse-engineered by the GUI; provisioning from the GUI migrates them
  to the shared config-file service shape.
- The updater stages verified release archives. Full in-place replacement of a
  running desktop executable remains a future installer/helper step.

## v0.1.0 — 2026-06-19

Adds the first `netviz-probe` headless scanner and its AnchorDesk
integration. A netviz instance deployed on a customer LAN can now act as a
probe: it scans the network and pushes the devices it finds to an AnchorDesk
backend, which upserts them and links them to tickets.

Added:

- `netviz-probe` headless scanner binary built on the shared scanner core, with
  no desktop/Wails/UI dependencies.
- `internal/anchordesk` package: serializes host observations to the
  AnchorDesk probe device contract (v1) and provides a transport-only client
  for the probe ingest endpoints.
- Device push: `POST /probe/devices` after each completed scan. Records are
  keyed for upsert (id falls back mac → ip), so re-scanning updates devices
  rather than duplicating them.
- Heartbeat: periodic `POST /probe/heartbeat` carrying the probe version and
  scanned CIDR.
- Flag and environment configuration: `-cidr`, `-url`, `-key`, `-interval`, and
  `-once`, with `NETVIZ_ANCHORDESK_URL` / `NETVIZ_ANCHORDESK_KEY` env
  fallbacks that keep the API key out of process listings and shell history.
- Bounded-backoff retry that holds undelivered records for the next cycle
  instead of dropping them.
- Inventory filtering that skips never-responsive CIDR addresses while still
  reporting previously observed devices as down on later scans.
- Native service management through the probe binary: `install`, `start`,
  `stop`, `restart`, `status`, and `uninstall` register and control a Windows
  service, Linux systemd unit, or macOS launchd daemon.
- Cross-platform deployment guide covering credentials, host-network
  requirements, logging, upgrades, and troubleshooting.
- Transport and retry tests for authentication headers, heartbeat/device
  payloads, non-2xx responses, held batches, merge behavior, and backoff reset.

Notes:

- The probe authenticates to AnchorDesk with an API key issued once when an
  admin registers the probe; it is sent as the `X-Probe-Key` header.
- The wire contract is owned by AnchorDesk (`NETVIZ_CONTRACT_VERSION = 1`).
  Keep `internal/anchordesk` in lockstep with its normalizer, or bump the
  contract version on both sides together.
- Standalone stdout JSON output and live per-device status streaming are not
  v0.1.0 features.

## v0.0.1

Initial desktop release target.

This release is larger than the original table-only milestone. The visual layer
became the core product experience, so graphing, hierarchy visualization,
monitoring, history, and CLI parity were pulled into v0.0.1.

Added:

- Native Go TCP-connect scanner for constrained LAN-oriented default ports.
- CIDR validation and bounded concurrency.
- Typed scan events: scan lifecycle, host discovery, hostname resolution, host
  enrichment, open ports, classification, host completion, and scan completion.
- Best-effort hostname resolution.
- Best-effort MAC/vendor enrichment from the local ARP cache.
- Device classification from open ports plus simple vendor/hostname hints.
- Wails desktop app.
- Live table view.
- Grouped graph view with clickable device details.
- Hierarchy visualization with firewall/root node and compact device circles.
- Checked-only/offline filtering in hierarchy view.
- Checked-only dead addresses hidden by default across the main views.
- Monitor mode with new, online, offline, changed, and stable device states.
- File menu actions for opening saved scan data, saving scan data, and saving
  CSV.
- SQLite local scan history.
- Latest-run diff support.
- CLI `scan`, `scan -save`, `history`, and `diff` commands.
- Placeholder server mode with `/healthz`, `/api/version`, `/api/scans`, and `/`.
- Dockerfile and compose file for server mode.
- Static `/docs` landing page for GitHub Pages.
- Self-hosted GitHub Actions for CI, Docker publish, desktop builds, and release
  artifacts.

Known limitations:

- Visualizations are useful but still early.
- Device classification is intentionally conservative and simple.
- MAC/vendor enrichment depends on the local operating system ARP cache.
- Server/probe ingest is not implemented yet.
- Installers/signing/notarization are not polished yet.
- This is not a vulnerability scanner, RMM, credential tool, or Nmap wrapper.

See [RELEASE_NOTES_v0.0.1.md](RELEASE_NOTES_v0.0.1.md) for the historical
product-facing release notes written at the time (practice retired after
v0.2.0 — see the note at the top of this file).
