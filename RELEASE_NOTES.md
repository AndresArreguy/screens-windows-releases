# Screens 0.1.2 — Windows

Third Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.2 is the polish
release on top of 0.1.1.

## Install

Download `Screens_0.1.2_x64-setup.exe` and run it. Per-user install (no admin), offline WebView2
included, Start-menu shortcut, and the library survives uninstall. The library defaults to
`%LOCALAPPDATA%\Screens\Library`; another folder can be chosen from the Library panel.

## New since 0.1.1

- **Bible verse navigation:** Prev/Next verse in the Bible tab, and the verse currently on the
  screens is highlighted in the passage. Clicking a verse still projects it directly.
- **Per-slide media background:** selecting a slide in the grid now enables "Set slide background"
  in the Media tab.
- **Theme for one presentation:** the Theme sheet can apply the theme to the open presentation
  (`presentations_set_theme`) as well as editing the theme.
- Fixes and the 0.1.1 feature set: Bible tab, Scripture theme, theme controls, bulk `.txt` import,
  group letters/item jumps, logo/F6, live preview, media server/stacking fixes.

## Known limitations

- Object editor, looks/canvases, macros, lower thirds, NDI, DeckLink, MIDI, ProPresenter API,
  streaming, remote control, the Claude connector and Mac library import are not in this build.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The Bible is KJV only; runtime import of another Bible JSON is not in this build.
- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway. A code-signing certificate removes it in a future release.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
91178b4b6c434901328491fcbc094f1f48bb153a773967e678448924a2dbc856  Screens_0.1.2_x64-setup.exe
```

## License and trademarks

Apache-2.0; see `LICENSE` and `NOTICE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. The KJV is public domain in most countries; in the United
Kingdom rights are vested in the Crown.
