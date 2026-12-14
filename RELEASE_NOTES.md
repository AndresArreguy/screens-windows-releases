# Screens 0.1.3 — Windows

Fourth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.3 bundles the
Spanish Bibles and adds the translation selector.

## Install

Download `Screens_0.1.3_x64-setup.exe` and run it. Per-user install (no admin), offline WebView2
included, Start-menu shortcut, and the library survives uninstall.

## New since 0.1.2

- **Spanish Bibles bundled:** LBLA, NBLA, NTV, NVI (Español, América Latina), RVA2015, RVC,
  RVR1960 and TLA, alongside the KJV.
- **Bible translation selector** in the Bible tab; the choice is remembered for the next launch.
- Verse-by-verse navigation, highlighted live verse and direct projection (no saved slides) work
  with every bundled translation.
- 0.1.2 improvements: per-slide media backgrounds, "Use for this presentation" in the theme sheet.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license. They are bundled for this
church build with the operator's permission; the copyright notices are in `NOTICE` (installed with
the app). Do not redistribute this installer outside the permission you have for those texts.

## Known limitations

- Object editor, looks/canvases, macros, lower thirds, NDI, DeckLink, MIDI, ProPresenter API,
  streaming, remote control, the Claude connector and Mac library import are not in this build.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
2e10b1c513202163b21ca20cb535e20dd0ce606f68e217f157de949b372070dc  Screens_0.1.3_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
