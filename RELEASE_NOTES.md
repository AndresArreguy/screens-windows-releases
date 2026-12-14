# Screens 0.1.6 — Windows

Seventh Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.6 makes the
Bible tab work in Spanish the way it should.

## Bible references

- **Spanish book names resolve**, with or without accents: `Génesis`, `Genesis`, `Salmos`, `Juan`
  and the RVR1960 spelling `S. Juan` all find the active Spanish text.
- **English aliases work against Spanish translations**: `jn`, `ps`, `1cor` resolve by the
  canonical book order, so `jn 3:16` with RVR1960 previews `S. Juan 3:16` instead of saying there
  is no book called `jn`.
- The **placeholder and the no-book example follow the active translation** (`Juan, o Jn` instead
  of `John, or jn`).
- The Rust parser has the same accent folding, `S.` handling and canonical fallback; this also
  fixes `bible_lookup` when a Spanish reference is typed directly.

## Typed chapter and verse

- **Chapter, From and To are text inputs now**, not dropdowns. The operator can type, erase and
  retype in place; an empty field keeps the current valid preview, and blur/Enter clamps values
  to the chapter or verse count (for example, 99 in John becomes 3 chapters / 36 verses).
- From and To still cannot cross: the field that moved wins and the other follows.

## Also in this build

- 0.1.5's single-monitor fix: a saved output on the operator monitor stays hidden at startup, the
  windowed **Test on this PC** preview, and the `Ctrl+Alt+Shift+H` hide-all shortcut.
- 0.1.4's startup update notice and 0.1.3's KJV + eight Spanish translations with the selector.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license; they are bundled for this
church build with the operator's permission. Copyright notices are in `NOTICE`, installed with the
app. Do not redistribute this installer outside the permission you have for those texts.

## Install

Run `Screens_0.1.6_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
52970325449b387815f96371f3a4fe7464571d043836e6ef89a5964b1e8c96ae  Screens_0.1.6_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
