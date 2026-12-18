# Screens 0.1.8 — Windows

Ninth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.8 is a maintenance
build on top of 0.1.7: the app features are the same, with two fixes and the QA/CI groundwork.

## Closing the window exits

- Closing the operator window with the title-bar X now ends the process. The hidden audience and
  stage windows kept the app alive with no visible window before.
- The library is flushed before exiting. If the flush fails, the window stays open and the
  operator bar says why instead of losing the last edit.

## Tests and CI

- Fixture round-trip tests no longer depend on `core.autocrlf`: `.gitattributes` forces LF.
- Vitest runs with `NODE_ENV=test`, so a global `NODE_ENV=production` no longer loads the
  production React build in tests.
- Two timing-sensitive UI tests wait for the passive effects they assert.
- Clippy 1.100 is clean across `screens-core` and `src-tauri`.
- CI on `main` runs `pnpm test`, `pnpm build`, `cargo test -p screens-core` and
  `cargo clippy --all-targets -- -D warnings`.
- QA deliverables in the source repository: manual QA matrix, written G3 QA script (clean
  install, restore, error states, 1366×768, projector replug, 30-slide stress, 2 h soak) and the
  one-page operator runbook.

## Also in this build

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

Run `Screens_0.1.8_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
d62e04890906d2a169f19df2896334fa2d48c33fc1c59eddb63d8d8c4a522933  Screens_0.1.8_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
