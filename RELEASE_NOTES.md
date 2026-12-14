# Screens 0.1.4 — Windows

Fifth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.4 adds the startup
update notice.

## Install

Download `Screens_0.1.4_x64-setup.exe` and run it. Per-user install (no admin), offline WebView2
included, Start-menu shortcut, and the library survives uninstall.

## New since 0.1.3

- **Update notice on launch:** the operator checks the public releases page once per start. When a
  newer version exists, a banner shows **Screens X.Y.Z is available** with **Download** (opens the
  release page) and **Later** (hides it for that version). It never blocks the app, never appears
  on the audience/stage windows, and is silent when offline or rate-limited.
- This is a notice, not an auto-installer: the operator downloads and runs the new setup.
- 0.1.3 content remains: KJV + LBLA, NBLA, NTV, NVI (Español, América Latina), RVA2015, RVC,
  RVR1960 and TLA, translation selector, verse navigation, per-slide media backgrounds and the
  theme-for-presentation control.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license; they are bundled for this
church build with the operator's permission. Copyright notices are in `NOTICE`, installed with the
app. Do not redistribute this installer outside the permission you have for those texts.

## Known limitations

- Object editor, looks/canvases, macros, lower thirds, NDI, DeckLink, MIDI, ProPresenter API,
  streaming, remote control, the Claude connector and Mac library import are not in this build.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
551c2e9f0a22710af1f6141fa0dd489709fa7fb2862e63f38880920986bd6491  Screens_0.1.4_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
