# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 9.6.x | ✅ |
| 9.5.x (upstream) | upstream tracker |

## Reporting a vulnerability

Open a **private** advisory via *Security → Advisories → New draft advisory*.
Include: app version, Windows build, GPU/driver, reproduction steps, and the `--diagnostics` output.

Do **not** open a public issue for:

* privilege escalation or persistence abuse
* anything that lets a local process read another app's window content
* installer or updater signature bypass

## Response targets

* Acknowledgement: 72 h
* Assessment: 7 days
* Fix in a patch release: 14 days for high severity, next cycle otherwise

## Build provenance

* Source tag for each binary is linked in the release notes (`vX.Y.Z`).
* Builds are reproducible with `build/pack.ps1` on a clean VM (Windows 10 21H2, .NET 8 SDK pinned in `global.json`).
* Only `main` is built; no CI secret has write access to releases.
* Hashes: `SHA256SUMS.txt` in every release, and the sums in each release note.

## Antivirus notes

Fresh unsigned GUI binaries that touch window/process APIs are routinely flagged by heuristics. Every release note carries the SHA-256 of both files, and the README explains the SmartScreen flow. If your engine still quarantines a build, attach the name and version to a false-positive issue — those are tracked per release, not dismissed.
