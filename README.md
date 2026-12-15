# NetViz
<img width="2160" height="1440" alt="NetViz Devices view: a table of devices with IP address, name and vendor, what changed, type and open ports, with one device's details open on the right" src="docs/assets/view-devices.png" />

**See everything on your local network — in seconds, with one download.**

NetViz is a free, open-source LAN scanner and network visualizer for Windows and
Linux. Point it at your network, hit scan, and watch devices appear live as a
list, in groups by type, and on a 3D map. Leave it running and it tells you
what changed: new devices, devices that went offline, devices whose ports moved.

It's a modern take on tools like Advanced IP Scanner and Angry IP Scanner, built
on a fast native Go scan engine.

No agents. No accounts. No Nmap. Just download and run.

> **Authorized use only.** Scan networks you own or have explicit permission to
> scan.

Windows builds are code-signed.

---

**Managing several sites?** In the NetViz console, register each scanner with
its own probe key and choose a site. The Network workspace shows the selected
probe's topology, and the Probes workspace holds company and device assignments.
See the [probe deployment guide](PROBE_DEPLOYMENT.md#managing-multiple-sites-from-the-netviz-console).

## Download

Grab the latest build from the
**[Releases page](https://github.com/Spillers-Technology/netviz/releases/latest)**.
There's nothing to install and no toolchain to set up.

| Platform | Download | Run |
| --- | --- | --- |
| **Windows** | `netviz-<version>-windows-amd64.zip` | Unzip, run **`netviz.exe`** in the extracted folder |
| **Linux** | `netviz-<version>-linux-amd64.tar.gz` | Extract, then run **`./netviz/netviz`** |

Each archive also bundles the `netviz-cli` command-line scanner, the headless
`netviz-probe`, and a SHA-256 checksum file to verify your download.

**macOS:** there's no prebuilt macOS download yet. NetViz builds from source on
macOS (see [For developers](#for-developers)); signed, notarized macOS builds
are deferred.

### Is it safe to run?

- **Windows builds are signed.** `netviz.exe` and the bundled tools carry an
  Authenticode signature with a trusted timestamp. Check it yourself:
  `Get-AuthenticodeSignature .\netviz.exe | Format-List Status, SignerCertificate`
  should report `Valid`. SmartScreen may still show "Windows protected your PC"
  for a newly published app until it builds reputation; choose **More info → Run
  anyway**.
- **Linux builds are not signed.** Verify the download against its `.sha256`
  file, and make sure the binary is executable: `chmod +x netviz/netviz`. The
  desktop app needs GTK 3 and WebKitGTK 4.1 (`libwebkit2gtk-4.1`).
- **Your data stays local.** Scan history lives in a SQLite database in your
  user config directory. It holds network inventory, not credentials. NetViz
  scans only the range you enter. Beyond that it contacts GitHub to check for
  updates, and the server you configure if you run a probe.

---

## Quick start

1. Launch **NetViz**.
2. NetViz fills in the network this PC is on, such as `192.168.1.0/24`. Change it
   if you want to scan a different range.
3. Click **Scan**. Devices stream in as they're found; click one for its details.
4. Switch between **Devices**, **Groups**, and **Topology** to look at the same
   scan three ways.
5. Click **Monitor** to re-scan on the interval you pick and flag what changes.
   **History** keeps past scans so you can compare them.

<p>
  <img width="49%" alt="Topology view in the dark theme: a 3D map with the gateway at the center and devices clustered by type around it" src="docs/assets/view-topology-dark.png" />
  <img width="49%" alt="Groups view: one card per device type listing its devices" src="docs/assets/view-groups.png" />
</p>

---

## What you get

- **Live discovery.** Enter a CIDR and NetViz TCP-connect scans a focused set of
  common LAN ports while results stream in. No raw packets, no SYN scans, no
  special drivers.
- **Three views of one scan.**
  - **Devices:** IP, name and vendor, what changed, type, open ports, MAC, and
    first- and last-seen times, with each device's details and history on click.
  - **Groups:** one card per device type that's present.
  - **Topology:** a 3D map with the gateway at the center and each device type
    as a cluster around it; taller devices have more open ports. It stays smooth
    well past a `/24`, and falls back to a flat map where 3D isn't available.
- **Light and dark themes** that follow your system, or pick one in Settings.
- **Monitor mode.** Re-scans on an interval and marks every device **new,
  online, offline, changed,** or **stable**, so you can watch the network move.
- **Names and vendors.** Hostname resolution plus MAC and vendor lookup (IEEE
  OUI) from your local ARP cache.
- **History you can diff.** Completed scans are saved locally, with per-device
  history. Pick any two runs to see which devices are new, missing, or changed.
- **Save, open, export.** Keep scans as NetViz JSON and reopen them later, or
  export to CSV from the File menu.
- **Updates that verify themselves.** The desktop app checks GitHub Releases,
  downloads on request, verifies the release checksum, and keeps the previous
  binary as a `.old` backup.

NetViz is intentionally focused. It is **not** an Nmap wrapper, vulnerability
scanner, credential tool, remote shell, or RMM platform. There's no remote
command execution.

---

## For IT teams and MSPs

The same scan engine runs without a desktop, so you can put NetViz on a customer
network and get a live device inventory back at your desk.

- **[Headless probe](#headless-probe)** runs unattended as a Windows service,
  systemd unit, or launchd daemon, scans on a schedule, and pushes what it finds
  to your backend. You can set one up from the **Probe** page in the desktop app.
- **[Server mode](#server-mode)** collects probe data into a web UI with the same
  3D network map as the desktop app. Run it from Docker, and put it behind
  SSO (OIDC) when it's exposed beyond a trusted LAN.
- **AnchorDesk** integration: probes push devices to an AnchorDesk backend so
  live device inventory shows up alongside tickets.

<img width="49%" alt="Probe page: configure reporting and install the persistent probe service" src="docs/assets/view-probe.png" />
<img width="49%" alt="History: compare two saved scans to see which devices joined, left, or changed" src="docs/assets/view-history.png" />

---

## Command line

Every release archive includes `netviz-cli`, which uses the same scan engine and
history store as the desktop app:

```sh
# Stream scan results as JSON
netviz-cli scan -cidr 192.168.1.0/24

# Save a scan to local history, then review it
netviz-cli scan -cidr 192.168.1.0/24 -save
netviz-cli history
netviz-cli diff
```

---

## Headless probe

`netviz-probe` is a headless build of the scanner for unattended use on a LAN.
It runs the same scan engine as the desktop app and CLI, then pushes the devices
it finds to an **AnchorDesk** backend or a `netviz-server`. A NetViz instance
deployed on a customer network can feed live device inventory into tickets.

```sh
# Scan once, push the results, then exit
netviz-probe -cidr 192.168.1.0/24 \
  -url https://rmm.example.com -key <probe-api-key> -once

# Run continuously: re-scan + push on an interval, with heartbeats in between
netviz-probe -cidr 192.168.1.0/24 -interval 60s \
  -url https://rmm.example.com -key <probe-api-key>

# Install the same configuration as an OS service (run as Administrator/root)
export NETVIZ_ANCHORDESK_URL=https://rmm.example.com
export NETVIZ_ANCHORDESK_KEY=<probe-api-key>
sudo --preserve-env=NETVIZ_ANCHORDESK_URL,NETVIZ_ANCHORDESK_KEY \
  ./netviz-probe install -cidr 192.168.1.0/24 -interval 60s
sudo ./netviz-probe start
sudo ./netviz-probe status
```

| Flag | Purpose |
| --- | --- |
| `-cidr` | IPv4 CIDR to scan (required) |
| `-url` | AnchorDesk base URL (or `NETVIZ_ANCHORDESK_URL`) |
| `-key` | Probe API key, sent as `X-Probe-Key` (or `NETVIZ_ANCHORDESK_KEY`) |
| `-interval` | Heartbeat / re-scan interval (default `1m`) |
| `-config` | Shared JSON config file for service/GUI-managed probes |
| `-once` | Scan once, push, and exit instead of running continuously |

Service commands are `install`, `start`, `stop`, `restart`, `status`, and
`uninstall`. The same binary registers a native Windows service, systemd unit,
or launchd daemon. Put the binary in its permanent location before installing
because the service registration points to that exact path.

The URL and key can come from the environment or from a shared config file. The
API key is issued once when an admin registers the probe in AnchorDesk. After
each scan the probe `POST`s its devices to `/probe/devices` (upsert-keyed, so
re-scans don't duplicate) and keeps itself marked online via periodic
`/probe/heartbeat`. A failed push is retried on the next cycle, not dropped. The
probe has no desktop, Wails, or UI dependencies.

See [PROBE_DEPLOYMENT.md](PROBE_DEPLOYMENT.md) for complete Windows, Linux, and
macOS GUI/CLI install, logging, upgrade, and troubleshooting instructions.

---

## Server mode

`netviz-server` accepts device pushes from `netviz-probe` (the same v1 wire
contract used for AnchorDesk) and serves the latest network state as a web UI
with the same 3D network map as the desktop app.

Start a local console with the published Linux amd64 image. The command
pins the 1.2.0 image while [registry publishing](https://github.com/Spillers-Technology/netviz/issues/21)
is under review. To run 1.2.1 from this checkout, build with
`docker build -f deploy/Dockerfile -t netviz:1.2.1 .` and use
`netviz:1.2.1` in place of the registry reference below.

```sh
docker run -p 127.0.0.1:8080:8080 \
  -v netviz-data:/data \
  ghcr.io/spillers-technology/netviz:1.2.0@sha256:6830244834db82c8ad59bd8706b65bdeb2bdbbbb3d62da025a7678efbfac9882
```

Open the console and register a scanner under **Probes**. Configure the scanner
with the console's reachable URL, its enrollment key, and its network range.
Deployments that still use a shared key can set `NETVIZ_INGEST_KEY`.
For other architectures, build from source with `deploy/Dockerfile`.

Open `http://localhost:8080/?demo` to preview the map with sample data.
Configure OIDC before publishing the management console to an untrusted network.

To require SSO sign-in for the web UI and read APIs, point the server at any
OIDC identity provider (Entra ID, Google, Keycloak, Authentik):

```sh
netviz-server -oidc-issuer https://login.example.com/realms/main \
  -oidc-client-id netviz -public-url https://netviz.example.com
# NETVIZ_OIDC_CLIENT_SECRET and NETVIZ_SESSION_SECRET via environment
```

Register `<public-url>/auth/callback` as the redirect URI with your IdP.
Without `-oidc-issuer` the server runs in trusted-LAN mode (no web sign-in)
and says so at startup. Probe endpoints always authenticate with the ingest
key; machines don't do SSO.

---

## Compatibility and semver

From v1.0.0, NetViz follows semantic versioning over these surfaces:

- **Probe wire contract v1** (`/probe/devices`, `/probe/heartbeat`,
  `X-Probe-Key`, shapes in `internal/anchordesk`): frozen; breaking changes
  bump the contract version on both ends together.
- **CLI flags** for `netviz-cli`, `netviz-probe`, and `netviz-server`:
  existing flags keep their meaning; removals are major-version events.
- **File formats**: saved scan JSON, CSV export, and the probe config file
  stay readable across minor versions.
- **SQLite history schema**: migrated in place on open; upgrading NetViz
  never loses local history.

Internal Go packages (`internal/...`) are **not** a supported API surface.
Security posture and threat model live in [SECURITY.md](SECURITY.md).

---

## For developers

You only need this section to develop NetViz or build it yourself. Most people
should just [download a release](#download).

**Prerequisites:** Go 1.27.5, Node.js + npm, and the
[Wails v2](https://wails.io/) CLI.

On Linux distributions that ship only WebKitGTK 4.1 (Debian 13, Ubuntu 24.04+),
add `-tags webkit2_41` to `wails dev` and `wails build`.

```sh
# Run the desktop app in dev mode
npm ci --prefix desktop/frontend
cd desktop && wails dev

# Or produce a packaged build
make build-desktop
```

Other targets:

```sh
make test          # go test ./...
make lint          # go vet ./...
make build-cli     # native CLI scanner
make build-server  # netviz-server: probe ingest + web UI
make build-probe   # netviz-probe headless scanner (see "Headless probe" above)
make build-web     # rebuild the server web UI into internal/server/webdist
```

The SQLite history store uses the pure-Go `modernc.org/sqlite` driver, so no
CGO is required.

### Architecture

NetViz is built around one rule:

```text
ScanEngine -> EventBus -> Consumers
```

The scanner core (`internal/scanner`) has no dependency on Wails, React, the
HTTP server, storage, or UI code. Every view (devices, groups, topology, CLI
JSON, file export, and SQLite history) consumes the same typed event stream.

```text
Current consumers   Desktop devices · groups · 3D topology
                    CLI JSON output · file save/open · CSV export
                    SQLite history + diff · monitor mode
                    netviz-probe AnchorDesk reporter
                    netviz-server ingest + web UI (devices + 3D map)

Future consumers    websocket event streamer
```

### Docs screenshots

The product screenshots on the [GitHub Pages site](docs/index.html) and in this
README are captured from the real frontends with synthetic data; no live network
is required. The same run is the UI validation CI performs: every view, in light
and dark, at laptop and minimum window sizes (and phone width for the server UI),
fails on horizontal overflow, browser errors, or a blank 3D map.

```sh
npm run build --prefix desktop/frontend && npm run build --prefix web
npm ci --prefix docs/scripts && npx --prefix docs/scripts playwright install chromium
npm run capture --prefix docs/scripts       # validates; writes docs/assets/workspaces/
```

To refresh the published `docs/assets/view-*.png` images, serve the desktop
build (`npx vite preview --port 5173` in `desktop/frontend`) and run
`NETVIZ_PUBLISH_SCREENSHOTS=1 node docs/scripts/capture-desktop-media.mjs`. The
script injects a mock Wails bridge (Playwright `addInitScript`) and replays a
baseline + monitor scan, so every workspace renders with realistic devices and
monitor states.

---

## Release history

See [CHANGELOG.md](CHANGELOG.md) for what changed in each release,
[MILESTONES.md](MILESTONES.md) for the roadmap and acceptance criteria, and
[RELEASING.md](RELEASING.md) for the build and release process.

## License

MIT. See [LICENSE](LICENSE).

## Contributing

Issues and focused pull requests are welcome. Please read
[CONTRIBUTING.md](CONTRIBUTING.md) for authorized-use boundaries, local checks,
and platform-testing expectations.
