# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.3] - 2026-12-31

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038 and GO-2026-7052.

## [1.2.2] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.24`).
  No code of the tool changed. v1.2.1 was built with Go 1.27.1; `govulncheck
  -mode binary` finds 10 standard-library advisories in its darwin-arm64
  binary, in `crypto/tls`, `crypto/x509`, `net/http` and `net/textproto`:
  GO-2026-6603, GO-2026-6607, GO-2026-6608, GO-2026-6609, GO-2026-6611,
  GO-2026-6612, GO-2026-6613, GO-2026-6617, GO-2026-6809, GO-2026-6859. All are
  fixed by Go 1.27.4. Binary mode shows that an affected function is linked
  into the binary, not that the tool calls it; each advisory is described at
  `https://pkg.go.dev/vuln/<ID>`.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md`, `LICENSE` and
  `NOTICE.md`, compared in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [1.2.1] - 2026-09-06

### Changed

- **Third-party attributions moved from `LICENSE` to `NOTICE.md`, and the
  release archives now carry it.** The attribution appended to `LICENSE`
  defeated GitHub's licence-template match, so the repository read as "Other"
  rather than MIT. `LICENSE` is now the plain MIT text and the attributions
  live in `NOTICE.md`, which the packaging stages alongside `README.md` and
  `LICENSE` — Chart.js is bundled, so its notice has to travel with every
  distribution rather than sitting in the repository alone. Nothing about the
  licensing itself changed.

### Internal

- Homebrew tap generation (`make brew`), with the vendored formula template
  kept in sync with the org canonical.
- `make verify-release` refuses to publish a darwin zip that carries no
  notarization marker, or one rebuilt after its marker.
- `make test-linux` runs the test suite inside a Linux container, so the
  GOOS=linux branches are exercised before a linux/* binary ships.

## [1.2.0] - 2026-07-12

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard.
- **darwin code-signature identifier** is now the canonical `jviz`
  (was `jviz-darwin-arm64`), set via `codesign -i` so it stays stable
  after the archived binary is renamed to its canonical name.

No change to the binary's behaviour — a packaging / build-config release.

## [1.1.1] - 2026-05-23

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `jviz-v1.1.1-darwin-{amd64,arm64}.zip` carry full Apple Developer
  ID Application signatures and notarization tickets from Apple. End
  users on macOS no longer need to bypass Gatekeeper with right-click
  → Open or `xattr -d com.apple.quarantine` on first launch; local
  users who place `jviz` under Dropbox-synced (or any other
  FileProvider-managed) paths are no longer killed by macOS's
  ad-hoc + provenance distrust policy. Pipeline:
  `scripts/codesign-darwin.sh` + `scripts/notarize-darwin.sh`,
  driven by `make package`. Adopts the org-wide convention in
  `nlink-jp/.github` CONVENTIONS.md §Code Signing.
- **Release asset naming changed** from `jviz_<os>_<arch>.zip`
  (underscore-separated, version-less) to
  `jviz-vX.Y.Z-<os>-<arch>.zip` (hyphen-separated, versioned),
  aligning with the rest of util-series. LICENSE is now bundled
  alongside README.md in each zip.

No behaviour change to the binary itself — feature-wise this is
identical to v1.1.0.

## [1.1.0] - 2026-03-28

### Added

- Light / dark theme support.
  - Defaults to the OS `prefers-color-scheme` setting.
  - Toggle button (☀ / 🌙) in the header for manual override.
  - Selection is persisted in `localStorage`.
  - Chart.js axis and grid colours update automatically on theme change.

## [1.0.1] - 2026-03-28

### Internal

- Added 11 unit tests covering `sseMessage`, `Hub` (snapshot, subscribe/unsubscribe, fan-out), and `decodeJSONStream`.
- Extracted `decodeJSONStream` helper for testability.
- Fixed potential infinite loop in `decodeJSONStream` when invalid non-JSON input precedes a valid JSON array: decoder is now rebuilt from buffered bytes after skipping to the next newline.

## [1.0.0] - 2026-03-28

### Added

- Initial release.
- Read JSON array from stdin or file (`--watch`).
- Local HTTP server with SSE-based live updates.
- Interactive browser UI with Chart.js: bar, line, pie, and table views.
- Column selectors for X-axis label and Y-axis value.
- Auto-open browser on start (`--no-open` to disable).
- Cross-platform builds: Linux amd64/arm64, macOS amd64/arm64, Windows amd64.
