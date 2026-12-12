# Screens 0.1.1 — Windows

Second Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.1 adds the Bible tab,
P1 authoring tools, the logo layer and the final MVP fixes on top of 0.1.0.

## Install

Download `Screens_0.1.1_x64-setup.exe` and run it. Per-user install (no admin), offline WebView2
included, Start-menu shortcut, and the library survives uninstall. The library defaults to
`%LOCALAPPDATA%\Screens\Library`; another folder can be chosen from the Library panel.

## New since 0.1.0

- **Bible tab** (Service | Library | Media | Bible): book autocomplete, chapter and verse selectors,
  verse preview; click a verse to project it directly, Next/Prev moves verse by verse. **No saved
  presentation, no slides to manage, no playlist.**
- **Scripture theme** seeded (76 pt, centred, `#090E14`); existing libraries get it on open.
- **Theme controls:** toolbar Theme sheet for size, weight, colour, alignment, uppercase, shadow.
- **Bulk .txt import:** one song per text file from a folder.
- **Group letters** C/V/B/P/T/E/I and **Ctrl+↑/↓** item jumps.
- **Logo layer:** Set as logo in the media bin; F6 shows it over the background.
- Live preview pane and output multiview; monitor replug/poll and output suspension events.
- Fixes: media server 404, video painting over the lyrics, Show now in the Bible, library
  open/restore, edit-as-text commands, live operator sync and the clock.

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
1e12043b786acea6ffdd9408c20051ef29fa6c459c2f331d98af7914845eaf30  Screens_0.1.1_x64-setup.exe
```

## License and trademarks

Apache-2.0; see `LICENSE` and `NOTICE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. The KJV is public domain in most countries; in the United
Kingdom rights are vested in the Crown.
