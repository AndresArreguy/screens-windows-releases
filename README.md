# Screens for Windows — releases

Public downloads for the Windows port of Churchfront Screens.

**Source code is private.** This repository only publishes installers and checksums; it contains
no source. The port is Apache-2.0; see `LICENSE` and `NOTICE`.

## Download

Open the latest release:

**https://github.com/AndresArreguy/screens-windows-releases/releases/latest**

Download `Screens_0.1.10_x64-setup.exe` (about 296 MB: it includes the offline WebView2 runtime).

The installer is per-user (no administrator password), creates a Start-menu shortcut, and keeps the
library when uninstalled. The library defaults to `%LOCALAPPDATA%\Screens\Library`; the app can open
another folder from the Library panel, and remembers the folder for the next launch.

## Verify the download

```powershell
certutil -hashfile "Screens_0.1.10_x64-setup.exe" SHA256
```

The expected checksum is in `SHA256.txt` and in the release notes.

## Windows SmartScreen

The installer is **not code-signed**, so Windows may show *"Windows protected your PC"*. Choose
**More info → Run anyway**. A code-signing certificate removes this warning in a future release.

## In 0.1.10

0.1.10 has no runtime changes: it adds automated tests for the output multiview. From 0.1.9:

Updates install from the app: **Download now** on the startup banner downloads the new installer,
verifies its signature, installs it quietly and restarts Screens on the new version. **Change
folder** in the Library panel now remembers the chosen library folder across launches, and
`--library <path>` on the command line also works.

Songs from lyrics, service order, Show mode, audience output on a projector/second monitor, image
and video backgrounds, stage display, Bible tab with book/chapter/verse pickers, verse-by-verse navigation, direct live
projection (no saved slides) and KJV + eight Spanish translations, a startup update notice, safe one-monitor testing, accented Spanish book references, a reference search field, typed chapter/verse fields, Scripture theme, theme controls with "use for
this presentation", per-slide media backgrounds, bulk .txt song import, logo/F6, backups/restore,
monitor replug, and an offline-WebView2 installer.

Not in this build: object editor, looks/canvases, macros, lower thirds, NDI, DeckLink, MIDI,
ProPresenter API, streaming, remote control, the Claude connector, and Mac library import.

## License and trademarks

Apache-2.0. "Churchfront" is a trademark of Churchfront LLC; this port does not use it in the app's
name or UI. The KJV text is public domain in most countries; in the United Kingdom rights are
vested in the Crown (see `NOTICE`).
