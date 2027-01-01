# Dictionaries for Recto

The dictionaries of Look Up in [Recto](https://github.com/Oussamalxrd/recto), an EPUB reader. Recto downloads one when you tap Download under Settings, Dictionaries. You don't need to get them here yourself.

| File | Dictionary | Made from | Size |
| --- | --- | --- | --- |
| `en-1.dictionary` | English | [English Wiktionary](https://en.wiktionary.org/) | 38.2 MB |
| `ar-2.dictionary` | Arabic, explained in English | [English Wiktionary](https://en.wiktionary.org/) | 5.7 MB |
| `fr-1.dictionary` | French | [French Wiktionary](https://fr.wiktionary.org/) | 34.1 MB |
| `de-1.dictionary` | German | [German Wiktionary](https://de.wiktionary.org/) | 29.5 MB |
| `es-1.dictionary` | Spanish | [Spanish Wiktionary](https://es.wiktionary.org/), some entries from the [English](https://en.wiktionary.org/) one | 13.5 MB |
| `en-ar-1.dictionary` | English, explained in Arabic | [English Wiktionary](https://en.wiktionary.org/), its tables of translations; words and forms from the English one | 1.2 MB |
| `en-fr-1.dictionary` | English, explained in French | [French Wiktionary](https://fr.wiktionary.org/); words and forms from the English one | 4.4 MB |
| `en-de-1.dictionary` | English, explained in German | [German Wiktionary](https://de.wiktionary.org/); words and forms from the English one | 2.8 MB |
| `ar-fr-1.dictionary` | Arabic, explained in French: the first one, for Recto 1.6 | [French Wiktionary](https://fr.wiktionary.org/); words and forms from the English one | 4.3 MB |
| `ar-fr-2.dictionary` | Arabic, explained in French | [French Wiktionary](https://fr.wiktionary.org/) and, through English, the [English](https://en.wiktionary.org/) one, with the help of [FreeDict](https://freedict.org) | 4.3 MB |
| `ar-de-1.dictionary` | Arabic, explained in German | [German Wiktionary](https://de.wiktionary.org/) and, through English, the [English](https://en.wiktionary.org/) one, with the help of [FreeDict](https://freedict.org) | 4.3 MB |
| `fr-en-1.dictionary` | French, explained in English | [English Wiktionary](https://en.wiktionary.org/); words and forms from the French one | 5.5 MB |
| `fr-ar-1.dictionary` | French, explained in Arabic | [English Wiktionary](https://en.wiktionary.org/), its tables of translations; words and forms from the French one | 2.0 MB |
| `fr-de-1.dictionary` | French, explained in German | [German Wiktionary](https://de.wiktionary.org/); words and forms from the French one | 2.4 MB |
| `de-en-1.dictionary` | German, explained in English | [English Wiktionary](https://en.wiktionary.org/); words and forms from the German one | 7.9 MB |
| `de-ar-1.dictionary` | German, explained in Arabic | [English Wiktionary](https://en.wiktionary.org/), its tables of translations; words and forms from the German one | 3.0 MB |
| `de-fr-1.dictionary` | German, explained in French | [French Wiktionary](https://fr.wiktionary.org/); words and forms from the German one | 6.4 MB |

A name with two languages, such as `de-en`, is a dictionary that explains the first one in the second. The number in a name is the version of the file. A published file is never changed or removed, because older versions of Recto still ask for it. A new one gets the next number.

## Source and licence

The entries are by the authors of [Wiktionary](https://www.wiktionary.org). Each entry in Look Up links to its page there, where its authors are listed under History.

The text of Wiktionary is under the [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE-CC-BY-SA-4.0.txt) (CC BY-SA 4.0), and most of it also under the [GNU Free Documentation License](LICENSE-GFDL-1.3.txt) (GFDL). The same goes for these files, except the two named next. The licence of Recto itself, AGPL-3.0, does not apply to them.

`ar-fr-2.dictionary` and `ar-de-1.dictionary` are under the [GNU General Public License, version 3](LICENSE-GPL-3.0.txt), without any warranty. They were made with the help of the Arabic-English dictionary of [FreeDict](https://freedict.org) 0.6.3, which is the Arabic Wordlist by Arabeyes.org, under the GNU General Public License, version 2 or any later version. CC BY-SA 4.0 allows its texts to go into a work under version 3.

What was changed: the entries were shortened and rearranged for Recto. They were taken out of Wiktionary with [wiktextract](https://github.com/tatuylonen/wiktextract) by Tatu Ylonen, by way of [kaikki.org](https://kaikki.org), from its state of 30 October 2026.

The tool that makes the files, and so the source of the two under the GNU General Public License, is [`tools/dictionary.mjs`](https://github.com/Oussamalxrd/recto/blob/main/tools/dictionary.mjs), and what a file looks like inside is described in [`file.js`](https://github.com/Oussamalxrd/recto/blob/main/web/js/dictionary/file.js).

Recto is not affiliated with Wiktionary or the Wikimedia Foundation.
