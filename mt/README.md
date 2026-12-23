# The words behind Hindi to English

NoteOS turns spoken Hindi into English on your own device. These are the files it uses. The Android app carries them inside it. The website loads them once from here, checks each one against its SHA-256 fingerprint, and keeps them in the browser.

| File | What it is | From |
| --- | --- | --- |
| `engine.js`, `engine.pack` | Bergamot Translator, compiled to WebAssembly (npm `@browsermt/bergamot-translator` 0.4.9) | https://github.com/browsermt/bergamot-translator |
| `model.pack`, `lex.pack`, `vocab.pack` | Firefox Translations model, Hindi to English | https://github.com/mozilla/firefox-translations-models |
| `words.txt` | The whole words found in that model's vocabulary | made from `vocab.pack` |

All of them are under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). `.pack` files are the originals, compressed with gzip and otherwise unchanged. NoteOS isn't made or endorsed by Mozilla.
