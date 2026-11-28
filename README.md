# Adventist Hymnal - MediaShout Format

Adventist Hymnal Text in MediaShout format for import on Proclaim presentations software.
The spelling of the text is Australian English.

All hymns are in the `MediaShout/` folder, one file per hymn number. Each file's `Copyright:` header records its status: `Public Domain`, `Projection Permitted Under` (with the licence number in the `CCLI:` field), or `Projection Not Permitted`. The `Author:` header lists the credits printed in the hymnal as `Words: …; Music: …` (dates left out; `Tr.` translator, `Arr.` arranger, `alt.` altered). **Workaround:** lyric lines that end in a colon carry an invisible word joiner (U+2060) after the colon; without it Proclaim's importer treats such a line as a section label and shows it as literal `{text}`. This is a workaround for the importer, not part of the hymn text; keep it when editing those lines. See https://corporate.adventistchurch.com/music-copyright/ for more information.

There is a variation from MediaShout in that stanzas are formatted  {Verse #} rather than Verse #: See http://www.mediashout.com/guide/prepare-a-lyric-text-file-for-import
