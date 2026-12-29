# Windows and Linux

The launcher ships for Windows and for Linux, and the two stay level: **every update goes to both platforms**.
A change isn't done when it works on Windows; it's done when the Linux build has it too and both are released
under the same version.

## What each update needs

1. Build and test it on Windows: `npm test`, `npm run lab`, and the C++ builds if `old/` changed.
2. Port it to the Linux build. Anything that calls a Windows-only API, path, registry key or tool gets a Linux
   equivalent, or is left out on Linux with a note in the log below. The Linux build is built and tested in WSL
   (distro `Ubuntu`, on the ext4 side, WSLg for the window).
3. The same checks pass on Linux, including the lab.
4. Cross-play still works between Windows and Linux, for PC games and Flash games.
5. Release both under the same version tag. Windows: the setup exe, the launcher exe and `latest.json`. Linux:
   `MultiplayerEverythingLauncher.appimage` and `MultiplayerEverythingLauncher.tar.gz` (the source). Both use the
   icons in `src-tauri/icons/`.

If one platform can't get an update yet, say so in the release notes and add it to the log, so the next session
picks it up.

## Linux specifics

- PC games launch through Steam: the native Linux build when the game has one, otherwise Proton.
- Flash games use Ruffle Together where the Linux build supports it.
- The Linux port is being built on the `linux-port` branch; until it's merged, port each update made on `main`
  to that branch as well.

## Log

Newest first. One line per update: version, what changed, and whether each platform has it.

| Date | Version | Change | Windows | Linux |
|---|---|---|---|---|
| 2026-11-11 | next | HTML5 games in the launcher's own window, step 1 (docs/BUILTIN_BROWSER_PLAN.md): config only. Adds players `kind: "window"`, top-level `runtimes[]` (Node.js), `server.runtime`, `server.lines` (code/ready/error), `${CODE}` in server args and an action `window` size. Nothing ships it yet, and a window player is refused until the window exists | yes, not released | shared Rust; the window itself will use WebKitGTK on Linux |
| 2026-12-29 | 1.0.48 | Release builds leave out the build PC's folder paths; no change for players | yes | comes with the Linux build |
| 2026-11-10 | 1.0.47 | Spore is link-only: Windows Defender flags both its releases, so the launcher no longer installs it | yes, not released | launcher.json, comes with the Linux build |
| 2026-11-10 | 1.0.47 | Game page and cards: one red button with a More button, a list of what the game still needs, an Update badge on cards, no amber for what the launcher fetches itself, no X grade on cards | yes, not released | shared React, comes with the Linux build |
| 2026-11-06 | 1.0.47 | The app saves the game catalog (at most hourly, and on a download), so a new build of a Flash game file is offered and its host settings show | yes, not released | shared Rust, comes with the Linux build |
| 2026-11-06 | 1.0.47 | Developer records: `sourceGame`, `onlyIfFile`, `alternateExecutables`, `requires` with `sha256`, `absent`, `warn`, `url`; `connection` on the game's page; a zip with a non-ASCII file name unpacks (Windows `tar` skips it, Linux doesn't need this) | yes, not released | port with the Linux build |
| 2026-11-05 | 1.0.46 | mods-info as one zip (`downloads.modsInfoZip`, a new crate, `zip`), and `releases.json` instead of GitHub's API for our mods; refreshed on window focus. Reads WinHTTP on Windows | yes | port with the Linux build |
| 2026-11-05 | 1.0.46 | The launcher reads only mods-info `records/`: no fallback to the deleted `team/` and `community/` | yes | port with the Linux build |
| 2026-11-05 | 1.0.45 | One list of mods: mods-info `records/`, no Community mods category, A to Z, Made by | yes | port with the Linux build |
| 2026-11-05 | 1.0.45 | Controller: the Host and Join dialogs work, on-screen keyboard in the desktop window | yes | port with the Linux build |
| 2026-11-04 | 1.0.44 | Join by IP adds the game's port to an address typed without one | yes | port with the Linux build |
| 2026-11-04 | 1.0.43 | Lab: `communitymods` waits for the previous game to close and for the zip's subfolders (`ec1f773`) | yes | port with the Linux build |
| 2026-11-04 | 1.0.43 | Developers' Flash games come from mods-info, and the launcher makes their buttons | yes | port with the Linux build |
| 2026-11-04 | 1.0.42 | The app updates itself from a signed `latest.json` | yes | port with the Linux build |
| 2026-11-04 | — | Linux port started on `linux-port` (AppImage and source tar.gz, Steam with Proton or native builds) | — | in progress |
