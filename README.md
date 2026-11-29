# Adventist Hymnal - MediaShout Format

Adventist Hymnal Text in MediaShout format for import on Proclaim presentations software.
The spelling of the text is Australian English.

All hymns are in the `MediaShout/` folder, one file per hymn number. Each file's `Copyright:` header records its status: `Public Domain`, blank (words covered by CCLI; the licence number is in the `CCLI:` field and Proclaim adds its own licence text), `Licensed by SPD`, or `Not Licensed`. The status follows the licence of the words, not the music. `CCLI: 0` stops Proclaim linking a song to an unrelated CCLI number. Verses excluded from public domain (hymns 98, 200, 510, 637) are left out of `PlayOrder`. The `Author:` header lists the credits printed in the hymnal as `Words: …; Music: …` (dates left out; `Tr.` translator, `Arr.` arranger, `alt.` altered). **Workaround:** lyric lines that end in a colon carry an invisible word joiner (U+2060) after the colon; without it Proclaim's importer treats such a line as a section label and shows it as literal `{text}`. This is a workaround for the importer, not part of the hymn text; keep it when editing those lines. See https://corporate.adventistchurch.com/music-copyright/ for more information.

There is a variation from MediaShout in that stanzas are formatted  {Verse #} rather than Verse #: See http://www.mediashout.com/guide/prepare-a-lyric-text-file-for-import

`hymn-metadata.csv` lists the tune name, metre, time signature and key of every hymn as printed in the hymnal. Proclaim's text import has no fields for these. The key is deduced from the printed key signature (the hymnal does not print a key name) and `key_confidence` shows how sure that reading is; where a published chord file for the hymn fits the signature it was used to decide between a major key and its relative minor.
