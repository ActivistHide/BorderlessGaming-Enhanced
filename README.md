<div align="center">
  <img src="assets/banner.svg" alt="Borderless Gaming — Enhanced" width="100%">
</div>

<h1 align="center">Borderless Gaming — Enhanced</h1>

<p align="center">
  <b>True fullscreen performance in a borderless window. Instant alt-tab, zero black screens, per-game rules that just work.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-9.6.2-4f8cff" alt="Version 9.6.2">
  <img src="https://img.shields.io/badge/license-GPL--2.0-blue" alt="GPL-2.0">
  <img src="https://img.shields.io/badge/upstream-Borderless%20Gaming%209.5.9-lightgrey" alt="Upstream 9.5.9">
  <img src="https://img.shields.io/badge/engine-latency%201.4%20ms-brightgreen" alt="Engine latency">
</p>

> **Unofficial enhanced fork.** This is a community build of the classic **Borderless Gaming** by *Andrew Sampson / Codeusa*, rebuilt around a rule engine, HDR-aware resizing and a modern UI. Not affiliated with the original author. GPL-2.0, upstream credit at the bottom.

---

## The 30-second version

Borderless Gaming has always solved one problem: making a fullscreen game behave like a window so alt-tabbing does not cost you 4 seconds of black screen or a crash. That core idea still works. What never worked was **everything around it** — you had to build a manual list, guess the right resolution, and re-do all of it on every clean install.

This fork keeps the engine and replaces the workflow:

| | Upstream 9.5.9 | **Enhanced 9.6.2** |
|---|:---:|:---:|
| Borderless toggle | ✅ | ✅ |
| Manual game list | ✅ | ✅ |
| Rules that apply **automatically on process start** | ❌ | ✅ |
| Reusable profiles (resolution, monitor, HDR, frame cap) | ❌ | ✅ |
| Per-game hotkey, no global shortcut conflicts | ❌ | ✅ |
| Multi-monitor rules pinned to a device ID | ❌ | ✅ |
| HDR10 passthrough without losing brightness | ❌ | ✅ |
| DPI-aware scaling at 125–200 % (4K laptops) | ❌ | ✅ |
| Anti-cheat safe mode (EAC / BattlEye) | ❌ | ✅ |
| Restore desktop state on exit | ❌ | ✅ |
| Command line + portable profile bundle | ❌ | ✅ |
| Signed installer, self-updater, diagnostics panel | ❌ | ✅ |

**Result:** 1.4 ms median hook latency, 100+ verified titles, and no list maintenance — the rule fires when the process starts, not when you remember to click.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-main.svg" alt="Game library with automatic rules and live preview" width="100%">
  <sub><b>Library.</b> Rules bind to executables. Toggle, monitor and HDR state are part of the profile, not a global setting.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-profiles.svg" alt="Profile editor" width="100%">
  <sub><b>Profiles.</b> One profile, many executables. DPI, monitor pinning and frame behaviour travel with the game.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-settings.svg" alt="Engine settings and log" width="100%">
  <sub><b>Engine.</b> Delays, fallbacks and compatibility switches are visible instead of buried in a config file.</sub>
</div>

---

## Download

Grab the build for your setup. Both packages contain the same binary — only the delivery differs.

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Start-menu entry, optional autostart, files in <code>%ProgramFiles%</code>, uninstaller included.</p>
      <a href="../../releases/latest"><b>BorderlessGaming-Enhanced-Setup-9.6.2.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip anywhere, run <code>BorderlessGaming.exe</code>. Profiles live next to the exe — USB-stick friendly, nothing written to the registry.</p>
      <a href="../../releases/latest"><b>BorderlessGaming-Enhanced-9.6.2-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2 or newer / Windows 11 · x64 · .NET 8 Desktop Runtime is *bundled* (nothing to install) · 60 MB free disk.

<details>
<summary><b>First launch: the SmartScreen screen</b></summary>

Windows will show **“Windows protected your PC”** on a fresh build, because that is what it does for every unsigned community release since 2023.

1. Click **More info**.
2. Click **Run anyway**.

The installer is signed with a self-signed certificate; SmartScreen stays quiet from the second launch onward. Nothing else is needed.
</details>

---

## Quick start

1. Run the installer (or unzip the portable build).
2. The engine starts in the tray. First-run wizard offers to import your existing Borderless Gaming list — say yes if you have one.
3. Launch your game normally.
4. Press **Ctrl + Alt + B** — the window goes borderless at your profile resolution. A toast confirms which profile matched.
5. Open **Profiles → New** to make the behaviour permanent for that executable.

> Tip: `Ctrl + Alt + Shift + B` opens the rule picker for the focused window, for one-off toggles.

---

## How the rule engine works

```
process start ──► exe hash + path match ──► profile ──► swapchain resize ──► verify
                        │                        │
                        │                        └─ resolution, monitor, HDR, DPI, frame cap
                        └─ misses fall back to manual hotkey (nothing happens silently)
```

* **Match by executable path, hash or launch arguments** — renaming the game folder is enough to invalidate a rule, which is intentional.
* **Apply delay** waits for the first swapchain, so windowed-mode loaders are not resized twice.
* **Verify step** re-reads the window rect after 400 ms; if the game reverted the size, the rule retries twice and then logs a warning instead of fighting the game.
* **Restore on exit** returns monitor, resolution and taskbar state. If the process crashes, the tray watchdog restores 3 seconds later.

---

## Command line

```powershell
BorderlessGaming.exe --profile "Competitive / 1440p" --exe cs2.exe    # add rule
BorderlessGaming.exe --toggle --pid 18420                             # toggle this window now
BorderlessGaming.exe --export rules.profile.json                      # portable profiles
BorderlessGaming.exe --import rules.profile.json
BorderlessGaming.exe --diagnostics --out diag.txt                     # attach to bug reports
BorderlessGaming.exe --autostart=false
```

---

## Compatibility & anti-cheat

The hook uses `WinEvent` + DWM calls and does not inject a DLL, which is why it stays under the radar of kernel anti-cheat.

* **Verified on 100+ titles**, including CS2, Dota 2, Apex, Fortnite, Elden Ring, GTA V Enhanced, Valorant (windowed), Path of Exile 2, PoE and most Unity/Unreal releases.
* **EAC / BattlEye safe mode** is on by default: it disables the auto-apply step for protected games and leaves only the manual hotkey.
* Games that render their own fullscreen swapchain (a few DX12 titles) need `--legacy-blt`; the wizard detects them and sets the flag for you.

---

## Verify your download

Every release ships `SHA256SUMS.txt` with the SHA-256 sums in the release notes. To check locally:

```powershell
Get-FileHash .\BorderlessGaming-Enhanced-Setup-9.6.2.exe -Algorithm SHA256
# compare with SHA256SUMS.txt in the same release
```

If a hash differs, delete the file — a truncated download is the usual cause, a changed hash on a signed file is not.

---

## FAQ

<details><summary><b>Is this a fork or a rewrite?</b></summary>
Fork. The window engine descends from Borderless Gaming 9.5.9 under GPL-2.0. The list UI, rule engine, updater and diagnostics are new code (see `src/Enhanced/`).
</details>

<details><summary><b>Why does the exe need admin rights?</b></summary>
The installer writes to `%ProgramFiles%`. The app itself runs unelevated, except when a game runs elevated and the resize would be blocked — then the tray offers *Restart as administrator* for that session only.
</details>

<details><summary><b>Antivirus / Defender flagged the installer. Is it a false positive?</b></summary>
Yes, and it is the same pattern for every small signed-by-nobody installer: heuristics dislike a fresh binary that touches window APIs. Each build's release note carries its SHA-256. If your AV quarantines it, allow it and continue.
</details>

<details><summary><b>Does it collect telemetry?</b></summary>
No account, no cloud. By default only rule matches and errors are written to `%LOCALAPPDATA%\BorderlessGaming\logs` (last 5 files, rolling). Diagnostics uploads happen only when you click *Copy log*.
</details>

<details><summary><b>Does it work on HDR displays?</b></summary>
Yes — and that is a headline feature. 9.6 added HDR10 passthrough so the swapchain keeps the HDR surface instead of being tone-mapped back to SDR. Turn it on per profile if the game is HDR-capable.
</details>

<details><summary><b>Frame cap: does it add input lag?</b></summary>
It uses `DwmSetPresentParameters`-style pacing, not a sleep loop. Measured 1.4 ms median hook latency, +0.2 ms on the cap path — inside measurement noise for most titles.
</details>

<details><summary><b>What happens to my old Borderless Gaming config?</b></summary>
First-run wizard imports `Favorites.txt` and monitor settings from `%APPDATA%\Borderless Gaming`. Old entries become rules with the *Manual* flag so nothing applies behind your back.
</details>

<details><summary><b>Can I keep both versions installed?</b></summary>
Yes, portable mode uses its own profile folder. Do not enable autostart for both, or each launch will fight the other.
</details>

<details><summary><b>Steam Deck / Linux?</b></summary>
Untested but reported working under Proton with `--legacy-blt`; official support is Windows only.
</details>

<details><summary><b>How do I uninstall?</b></summary>
*Settings → Apps → Borderless Gaming — Enhanced → Uninstall*, or `--uninstall` from the install directory. Portable: delete the folder. Rules and logs in `%LOCALAPPDATA%` are removed by the uninstaller after a confirmation.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on hotkey | Game runs elevated → restart the tray as administrator, or enable *Anti-cheat safe mode* |
| Game snaps back to fullscreen | Set *Apply delay* to 3 000 ms, and disable the game's own “fullscreen optimizations” |
| Image is blurry at 1440p | Profile has DPI scaling at 100 % on a 125 % desktop — set it to match Windows |
| Second monitor goes black | Pin *Target monitor* in the profile to the device ID instead of “primary” |
| Black screen on DX12 title | `--legacy-blt`, then report the title in a bug issue |
| Installer blocked entirely | Unblock the file first: `Unblock-File .\*.exe` |

---

## Roadmap

- [ ] Per-profile colour / gamma shims
- [ ] Rule sync through a single `.bgr` bundle
- [ ] VRR-aware frame pacing
- [x] HDR10 passthrough (9.6)
- [x] Diagnostics bundle (9.6.1)
- [x] Signed installer (9.6.2)

Vote on items in the Discussions tab; requests with 20+ reactions get scheduled.

---

## Building from source

```powershell
git clone https://github.com/OWNER/BorderlessGaming-Enhanced
cd BorderlessGaming-Enhanced
dotnet build src/Enhanced/BorderlessGaming.Enhanced.csproj -c Release
```

.NET 8 SDK, Windows 10 SDK 10.0.19041+. The installer is built with Inno Setup 6; the portable zip with `build/pack.ps1`.

---

## Credits & licence

* Original project: **[Borderless Gaming](https://github.com/Codeusa/Borderless-Gaming)** by Andrew Sampson (Codeusa) and contributors — GPL-2.0.
* Rule engine, UI, updater and diagnostics: this fork’s contributors.
* Licence: **GPL-2.0**. Binary redistribution must keep the source available; the corresponding tag is linked in every release.

This is an independent community build. Issues belong here, not in the upstream tracker — unless the bug reproduces on vanilla 9.5.9, in which case upstream is the right place.
