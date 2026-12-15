# Releasing NetViz

NetViz builds Linux packages and container images on GitHub-hosted Ubuntu.
The Windows build uses a GitHub-hosted runner by default. Both Windows
runner options use the same release environment and signing checks.

Release artifacts are early FOSS builds. The desktop app is not yet a polished
signed installer; `netviz-probe` is a native binary with built-in service
registration.

## Required Runner Labels

Publication uses `windows-latest`. Manual release builds can select
`hosted=false` to use an online `self-hosted, Windows` runner.

## Runner Tooling

The workflows install Go and Node. The Linux release job installs GTK 3 and
WebKitGTK 4.1 from Ubuntu 24.04 for Wails. Windows needs a tool cache path without
spaces, so the workflows set `RUNNER_TOOL_CACHE` and `AGENT_TOOLSDIRECTORY` to
`C:\actions-toolcache`.

The `Windows` runner also needs what code signing uses (see
[Windows Code Signing](#windows-code-signing)):

- PowerShell 7 (`pwsh`), which every Windows step already runs in
- The **Azure CLI** (`az`) on `PATH`: `azure/login` authenticates through it, and
  so does the signing action after it
- The .NET 8 runtime, which the Artifact Signing client library needs
- Outbound HTTPS to Azure, to `timestamp.acs.microsoft.com` (the timestamp
  countersignature) and to NuGet, from which the signing action fetches SignTool
  and its client library at run time

## Release Assets

When a GitHub Release is published, `.github/workflows/release.yml` builds and
uploads:

- `netviz-<tag>-linux-<arch>.tar.gz`
- `netviz-<tag>-windows-<arch>.zip`
- matching `.sha256` files

Each archive contains:

- desktop app at the archive root (`netviz.exe`, `netviz`, or `netviz.app`)
- `bin/` with the CLI, server, and headless probe binaries
- README, LICENSE, changelog, probe deployment guide, and milestone notes

Windows zips are intentionally flat: after a normal "Extract All", users should
see `netviz.exe` immediately in the extracted folder, not buried under
`desktop/` or another app subdirectory. Keep auxiliary binaries in `bin/`.

The desktop updater depends on those asset names and matching `.sha256` files.
Before publishing a release, confirm the release includes the platform archive
for each supported runner and that the checksum file contains the SHA-256 digest
for that exact archive.

The workflow also supports manual dispatch with a `tag` input to rebuild assets
for an existing release.

When self-hosted runners are unavailable, `deploy/Dockerfile.release` builds
the Linux and Windows archives (plus `.sha256` files) from any Docker host —
usage is documented at the top of that file. Every release must ship its
platform archives; do not publish a release without them. There is no macOS runner,
so no macOS archive is published.

**That fallback cannot sign.** It cross-compiles the Windows executables from
Linux, and Authenticode signing happens on the Windows runner. A Windows archive
from `Dockerfile.release` is unsigned, so it must not be published as a release
asset once releases are signed; bring the Windows runner back instead, or sign the
executables by hand (below) before archiving.

## Windows Code Signing

The Windows executables (`netviz.exe`, `netviz-cli.exe`, `netviz-server.exe`,
`netviz-probe.exe`) are Authenticode-signed with
[Azure Artifact Signing](https://learn.microsoft.com/azure/artifact-signing/).
The `build-windows` job signs them after building and before staging the archive,
so the zip and the SHA-256 the updater verifies describe the signed binaries. The
job fails rather than publish anything it could not sign.

- **Identity.** The workflow authenticates to Azure over OIDC with a federated
  credential; no secret is stored. It trusts exactly this repository's `release`
  environment, so only a job that declares `environment: release` can sign, and
  that environment accepts only `main` and `v*` tags.
- **Configuration** lives on the `release` environment (Settings → Environments):
  variables `SIGNING_ENDPOINT`, `SIGNING_ACCOUNT`, `SIGNING_PROFILE`,
  `SIGNING_EXPECTED_SUBJECT` and secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`,
  `AZURE_SUBSCRIPTION_ID`. The Azure side and these values were created by
  `scripts/setup-signing.ps1` in [spilloid/spoolsmith](https://github.com/spilloid/spoolsmith),
  which documents the whole setup in its `docs/code-signing.md`.
- **Try it without releasing.** Run the `Signing check` workflow
  (`gh workflow run signing-check.yml`). It builds and signs the same four
  executables and publishes nothing. Add `-f hosted=true` to run it on a
  GitHub-hosted runner, which tells a broken signing identity apart from a
  self-hosted runner that is missing a prerequisite.
- **Verify a download** with nothing installed but Windows:

  ```powershell
  ./scripts/verify-signature.ps1 -Files netviz/netviz.exe, netviz/bin/netviz-cli.exe
  ```

  Without a checkout, `Get-AuthenticodeSignature .\netviz.exe | Format-List Status,
  SignerCertificate` shows the same thing for one file. Every file must report a
  valid signature from the expected publisher, with a timestamp. The timestamp matters: Artifact Signing certificates last three
  days, so an untimestamped signature looks fine on release day and stops
  verifying a few days later.
- **Only signed builds stay on a release.** The `Release guard` workflow
  (`.github/workflows/release-guard.yml`) runs on a GitHub-hosted runner after
  `Release Builds` finishes, and on publish. It downloads every `.zip`/`.exe`/`.msi`
  asset, checks the zip against its `.sha256`, and verifies every executable inside
  with `scripts/verify-signature.ps1` against `SIGNING_EXPECTED_SUBJECT`. If a
  Windows archive is missing, unsigned, untimestamped or signed by the wrong
  publisher, it moves the release back to **draft**, which hides it from the public
  and from the desktop updater. Fix the assets and publish again. It cannot stop an
  upload, only what stays public: assets are attached after publishing. Re-run it
  by hand with `gh workflow run release-guard.yml -f tag=vX.Y.Z`.
- **Linux is not signed, and not covered by the guard.** There is no macOS
  archive: no macOS runner is available, and notarization is deferred (see
  [MILESTONES.md](MILESTONES.md)).
- **The publisher is an individual.** The certificate names its subject as an
  individual, so Windows shows that person as the publisher, not an organization.

## Release Checklist (every release)

Code health:

- `go test ./...` and `go vet ./...` at the repo root
- `cd desktop && go test ./...` (the desktop app is its own module)
- `npm run --prefix desktop/frontend build`
- `npm run --prefix web build` and commit any `internal/server/webdist` changes

Version and docs:

- Bump `internal/version/version.go` to the release version
- [CHANGELOG.md](CHANGELOG.md) entry with the release date — this is the sole
  release-notes location (per-version `RELEASE_NOTES_vX.Y.Z.md` files were
  retired after v0.2.0; do not add a new one)
- [MILESTONES.md](MILESTONES.md) status reflects what actually shipped
- README roadmap and feature text match the release

Functional spot checks:

- Desktop: scan a real /24; Devices, Groups, and Topology (3D and flat) stay responsive
- Server: `?demo` map renders; probe push creates then updates without
  duplicates; bad key gets 401; no key gets 503
- Probe: `-once` push against a live AnchorDesk or netviz-server
- Updater: Settings › Updates detects the previous release, downloads, verifies the
  checksum, and Install and restart swaps the binary (keep the `.old` backup)

Publishing:

- Run `gh workflow run signing-check.yml --ref main -f hosted=true`
  and verify success before tagging. For a self-hosted build, first confirm
  that runner is online and run the same check with `hosted=false`.
- Tag `vX.Y.Z` on the verified main commit and create a draft release
- Run `gh workflow run release.yml --ref main -f tag=vX.Y.Z` to stage the
  archives on the draft. Confirm both builds and signature checks pass.
  The release guard verifies published assets and ignores drafts.
- Verify the Docker workflow separately before changing the pinned image.
  Pull anonymously and check the digest, server version, UI and ingest behavior.
- Confirm each platform archive and its `.sha256` attach to the release
- Download the published Windows zip, extract it, and run
  `scripts/verify-signature.ps1` on `netviz.exe` and every `bin/*.exe` — CI
  verifies what it built; this verifies what users actually get
- Release notes mention authorized-use-only scanning
- Publish the verified draft. Publication triggers another release workflow,
  so check the resulting assets, checksums and guard again.

## v0.1.0 Checklist

- `go test ./...`
- `go vet ./...`
- `npm run --prefix desktop/frontend build`
- `npm run --prefix web build`
- `wails build` on available desktop platforms
- Build `netviz-probe` for Windows and Linux
- Install/start/status/stop/uninstall the probe on each release platform
- Run the probe twice against AnchorDesk and confirm the first ingest
  creates devices while the second updates the same devices without duplicates
- Confirm a bad probe key produces a useful non-2xx error
- Confirm platform service logs contain push and heartbeat results
- Confirm release notes mention authorized-use-only scanning
- Confirm [CHANGELOG.md](CHANGELOG.md) has the v0.1.0 notes
- Confirm [PROBE_DEPLOYMENT.md](PROBE_DEPLOYMENT.md) matches the shipped
  service commands
- Confirm the desktop app's Settings › Updates detects the release, selects the current
  platform asset, downloads it, and verifies the `.sha256` checksum
