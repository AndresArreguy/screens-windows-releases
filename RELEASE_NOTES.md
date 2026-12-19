# Screens 0.1.10 — Windows

Eleventh Windows build of the Screens port (Churchfront Screens, Apache-2.0). No runtime changes:
this build adds automated tests for the operator's output multiview and verifies the in-app update
path end to end.

## In this build

- Tests: `src/ui/Multiview.test.tsx` covers the per-screen tiles (PGM/IDLE/OFF), library name and
  role with window-label fallback, the "No output" empty state (unassigned or cleared slide layer),
  blackout and the single Program tile.
- QA: automated gate green on `main` (screens-core, screens lib and contract tests, clippy, 526
  frontend tests, build, fixture validation); operator layout checked at 1366×768 on 8 views (no
  horizontal scroll, no clipped controls).

## Also in this build

- 0.1.9: in-app updates from the startup banner; the chosen library folder is remembered across
  launches; `--library <path>` on the command line.
- 0.1.8: closing the operator window ends the process (flushing the library first); reproducible
  tests on Windows; CI on `main`; QA matrix, QA script and operator runbook.
- 0.1.7: accented Spanish book names and the single reference field.
- 0.1.6: text inputs for Chapter/From/To (type, erase, retype).
- 0.1.5: saved outputs on the operator monitor stay hidden at startup, windowed **Test on this
  PC**, and `Ctrl+Alt+Shift+H` hides all outputs.
- 0.1.4: startup update notice. 0.1.3: KJV + eight Spanish translations with the selector.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license; they are bundled for this
church build with the operator's permission. Copyright notices are in `NOTICE`, installed with the
app. Do not redistribute this installer outside the permission you have for those texts.

## Install

Run `Screens_0.1.10_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
7eee40d422b22bb1f780153a28fd1081bb32215bcf728c9aa8ebd1b0436efda4  Screens_0.1.10_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
