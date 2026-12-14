# Screens 0.1.5 — Windows

Sixth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.5 fixes the
single-monitor black overlay that could cover the operator at launch.

## The fix

- **A saved output on the operator monitor no longer opens at startup.** If a screen was assigned
  to the only monitor while testing, the output stays hidden (the assignment is kept), so the
  workspace is never covered by a fullscreen black window with no title bar.
- **Assigning the operator monitor is refused** with a sentence that points to the new test path.
  Assign a projector to put a screen on air.
- **Test on this PC** (Screens panel, per screen) opens the real output renderer in a normal,
  closable 960x540 window on the operator monitor. It writes no assignment and does not touch the
  library. It is refused while that screen is on air on another connected monitor.
- Closing an output window now hides it instead of destroying its webview, so the test window can
  be reopened immediately.
- **Ctrl+Alt+Shift+H** hides every output without changing assignments: an escape hatch if an
  output is ever in the way. The operator keeps the keyboard by design.
- A screen assigned to the operator monitor stays saved but is not placed automatically after a
  replug either; the assignment is only useful once it points at a second monitor.

## Also in this build

- 0.1.4's startup update notice: a newer public release shows a Download/Later banner.
- 0.1.3's Bible content and translation selector remain: KJV plus LBLA, NBLA, NTV, NVI
  (Español, América Latina), RVA2015, RVC, RVR1960 and TLA.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license; they are bundled for this
church build with the operator's permission. Copyright notices are in `NOTICE`, installed with the
app. Do not redistribute this installer outside the permission you have for those texts.

## Install

Run `Screens_0.1.5_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
3f0610899fde3bc8f0214902def891ec58c105a5e1500f997355625b12aca4a9  Screens_0.1.5_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
