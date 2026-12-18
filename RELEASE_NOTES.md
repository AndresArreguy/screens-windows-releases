# Screens 0.1.9 — Windows

Tenth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.9 brings in-app
updates and remembers the chosen library folder.

## In-app updates

- The startup banner's **Download now** checks the signed update manifest, downloads the installer,
  verifies its signature, flushes the library and installs quietly; Screens restarts on the new build.
- No browser and no manual download are needed. This release is the first with the updater built in:
  future releases install the same way. "Later" still dismisses the notice until the next launch.
- The installer remains unsigned for Windows SmartScreen; the update signature is a separate check
  the app performs before running the package.

## Library folder remembered

- **Change folder** in the Library panel now takes effect on the next launch: the chosen folder is
  saved in `%APPDATA%\com.churchfork.screens\settings.json`, so a library on a USB stick opens
  cleanly.
- `--library <path>` on the command line also works. Precedence: `--library` > `SCREENS_LIBRARY` >
  the remembered folder > `%LOCALAPPDATA%\Screens\Library`.

## Also in this build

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

Run `Screens_0.1.9_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
4862fb2f3d24223fef3516579575f67ea30b81c21e2a57bf6462edf44e0dbafe  Screens_0.1.9_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
