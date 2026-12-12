# Screens 0.1.0 — Windows MVP

First Windows build of the Screens port (Churchfront Screens, Apache-2.0).

## Install

Download `Screens_0.1.0_x64-setup.exe` and run it. Per-user install (no admin), offline WebView2
included, Start-menu shortcut, and the library survives uninstall. The library defaults to
`%LOCALAPPDATA%\Screens\Library`; another folder can be chosen from the Library panel.

## In this build

- Songs from pasted lyrics, edit as text, rename/delete.
- Service order: create a playlist, add songs, reorder, run.
- Show mode: slide grid, next/previous, next/previous item, blackout, clear bar, service strip.
- Audience output on a projector or second monitor, with dissolve.
- Image and video backgrounds from the media bin (H.264/MP4 recommended).
- Stage display: current/next text, notes, clock.
- KJV Bible (JSON): reference lookup, verse preview, Make slides, Add to service, Show now.
- Library backups/restore, read-only protection, error bar, monitor replug/poll.
- Installer with offline WebView2.

## Known limitations

- Object editor, looks/canvases, macros, lower thirds, NDI, DeckLink, MIDI, ProPresenter API,
  streaming, remote control, the Claude connector and Mac library import are not in this build.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The Bible is KJV only.
- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway. A code-signing certificate removes it in a future release.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
c5a9e0ccaf82fd3b19f535fd8105ff9118af38665b901c190e5fe1dbd2322413  Screens_0.1.0_x64-setup.exe
```

## License and trademarks

Apache-2.0; see `LICENSE` and `NOTICE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. The KJV is public domain in most countries; in the United
Kingdom rights are vested in the Crown.
