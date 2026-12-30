# Dictionaries for Recto

The dictionaries of Look Up in [Recto](https://github.com/Oussamalxrd/recto), an EPUB reader. Recto downloads one when you tap Download under Settings, Dictionaries. You don't need to get them here yourself.

| File | Dictionary | Made from | Size |
| --- | --- | --- | --- |
| `en-1.dictionary` | English | [English Wiktionary](https://en.wiktionary.org/) | 38.2 MB |
| `ar-2.dictionary` | Arabic, explained in English | [English Wiktionary](https://en.wiktionary.org/) | 5.7 MB |
| `fr-1.dictionary` | French | [French Wiktionary](https://fr.wiktionary.org/) | 34.1 MB |
| `de-1.dictionary` | German | [German Wiktionary](https://de.wiktionary.org/) | 29.5 MB |
| `es-1.dictionary` | Spanish | [Spanish Wiktionary](https://es.wiktionary.org/), some entries from the [English](https://en.wiktionary.org/) one | 13.5 MB |

The number in a name is the version of the file. A published file is never changed or removed, because older versions of Recto still ask for it. A new one gets the next number.

## Source and licence

The entries are by the authors of [Wiktionary](https://www.wiktionary.org). Each entry in Look Up links to its page there, where its authors are listed under History.

The text of Wiktionary is under the [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE-CC-BY-SA-4.0.txt) (CC BY-SA 4.0), and most of it also under the [GNU Free Documentation License](LICENSE-GFDL-1.3.txt) (GFDL). The same goes for these files. The licence of Recto itself, AGPL-3.0, does not apply to them.

What was changed: the entries were shortened and rearranged for Recto. They were taken out of Wiktionary with [wiktextract](https://github.com/tatuylonen/wiktextract) by Tatu Ylonen, by way of [kaikki.org](https://kaikki.org), from its state of 30 October 2026.

The tool that makes the files is [`tools/dictionary.mjs`](https://github.com/Oussamalxrd/recto/blob/main/tools/dictionary.mjs), and what a file looks like inside is described in [`file.js`](https://github.com/Oussamalxrd/recto/blob/main/web/js/dictionary/file.js).

Recto is not affiliated with Wiktionary or the Wikimedia Foundation.
