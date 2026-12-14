# Screens 0.1.7 — Windows

Eighth Windows build of the Screens port (Churchfront Screens, Apache-2.0). 0.1.7 makes accented
Spanish book names usable and adds a single reference field.

## Accented book names

The reference parser accepted only ASCII letters in the book part, so `Génesis`, `Éxodo`,
`Levítico`, `Números` and every other accented name was refused before the book lookup ran. That
is why a Spanish name looked valid in the picker but the preview said the reference could not be
read.

- `is_book_name` now accepts Unicode letters and combining accents.
- `book_index` folds accents, so `Genesis` and `Génesis` find the same book; the RVR1960 `S. Juan`
  honorific is optional when typing.
- English aliases (`jn`, `ps`, `1cor`) still resolve against a Spanish text by canonical book
  position.
- The displayed names keep their accents; the matching ignores them.

## Reference field

- Type or paste a complete reference: `Juan 3:16-18`, `jn 3:16`, `Génesis 1:1`, or `Juan 3` for a
  whole chapter.
- Press Enter or leave the field; Book, Chapter, From and To move together and the preview loads.
- A one-chapter book reads `Judas 3` as verse 3, as the Rust parser does.
- A reference that cannot be read (unknown book, chapter or verse out of range) says why and
  leaves the pickers where they were.
- The field follows the pickers when you change them by hand.

## Also in this build

- 0.1.6: text inputs for Chapter/From/To (type, erase, retype).
- 0.1.5: saved outputs on the operator monitor stay hidden at startup, windowed **Test on this
  PC**, and `Ctrl+Alt+Shift+H` hides all outputs.
- 0.1.4: startup update notice. 0.1.3: KJV + eight Spanish translations with the selector.

### Translation copyrights

The Spanish texts are not covered by this project's Apache-2.0 license; they are bundled for this
church build with the operator's permission. Copyright notices are in `NOTICE`, installed with the
app. Do not redistribute this installer outside the permission you have for those texts.

## Install

Run `Screens_0.1.7_x64-setup.exe`. Per-user install (no admin), offline WebView2 included, and the
library survives uninstall.

- The installer is unsigned: Windows SmartScreen may show "Windows protected your PC"; choose
  More info -> Run anyway.
- ProRes/MXF and most HEVC files do not decode in WebView2; use MP4/H.264.
- The physical projector/DPI/replug checks remain a manual gate.

## SHA-256

```
cdd035ba2aafa2774e4012cb645708990f672098a8318a5f01dd68d60c4f7ff4  Screens_0.1.7_x64-setup.exe
```

## License and trademarks

Apache-2.0 for the app; see `LICENSE`. "Churchfront" is a trademark of Churchfront LLC; this port
does not use it in the app's name or UI. Bible translation copyrights are listed in `NOTICE`.
