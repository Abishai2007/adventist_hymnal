# Layout principles for the MediaShout hymn files

These notes record what the owner has decided about how lyrics are laid out in `MediaShout/*.txt` for Proclaim slides. Read them before changing any line break or blank line. File format, headers and the U+2060 colon workaround are in `README.md`.

## How Proclaim treats the text

- One lyric phrase per line. A blank line inside a section starts a new slide.
- Proclaim shrinks text when a line is wide (it starts at about 35 or 36 characters, depending on the font) or when a slide has too many lines.
- Only line breaks and blank lines are ever adjusted here. The words never change, and the printed hymnal (PDF) is the source of truth for wording.

## The principles, in priority order

1. **Reading beats numbers.** Every number below is a guide. None of them overrides sentence structure, metre or cadence. When the numbers and the sense disagree, the sense wins. This has been the most repeated correction; do not apply the numbers mechanically.
2. **A slide is one unit as a person would read or sing it.** A unit is a sentence, a clause group, or a metrical phrase that is a complete thought. Never cut inside a unit. Do not merge two units into a bigger slide just to reach 4 to 6 lines; a 3-line slide is fine. Merge only a unit too small to stand alone (a one- or two-line echo or tag) into the unit it belongs to.
3. **Line width: about 30 is the ideal and 34 is a ceiling, not a law.** If a line goes slightly over and reads well, the reading wins. Do not split a line that fits and reads well to hit a number, and never split short lines just to make verses match. In practice: a line of 39 or more characters is split at a natural phrase break; a line of 35 to 38 is split only if a person would pause inside it, otherwise it stays whole; a line of 34 or fewer is left alone unless it mirrors a natural split in a sibling verse.
4. **Verses of one hymn look alike.** Work out the layout from the metre in one verse and apply the same cuts to the other verses. Where the text wraps differently in one verse, keep the same units and let the line counts follow them. Equal line counts are wanted where the natural lines allow it, but not at the price of chopping lines that fit.
5. **Slide size guide.** Up to 6 lines is normally one slide. For longer sections: 7 lines is 3+4 or 4+3, 8 is 4+4, 9 is 4+5 or 5+4, 10 is 5+5. Use these only where they agree with the units. Keep slides to 3 to 6 lines; a 7-line slide is an exception that needs a reason.
6. **Avoid ending a slide on a line that ends in a colon** unless the colon really closes the unit.

## Worked examples (the owner's own layouts)

Hymn 001, metre 14.14.4.7.8: three-line units, never 4+5 or 6+3.

```
Praise to the Lord,
the Almighty,
the King of creation!

O my soul, praise Him,
for He is thy health
and salvation!

All ye who hear,
Now to His temple draw near;
Join ye in glad adoration!
```

Hymn 239 is 3+3+3 per verse (three sentences, whole lines), not 5+5.

Hymn 185 keeps whole lines and 4+4 in every verse:

```
Jesus is all the world to me,
My life, my joy, my all;
He is my strength from day to day,
Without Him I would fall.

When I am sad to Him I go,
No other one can cheer me so;
When I am sad He makes me glad,
He’s my Friend.
```

## Working method that has worked (and what has not)

- Decide by reading, hymn by hymn, never by arithmetic. When delegating to agents, give them the owner's examples above and tell them the numbers are only a guide. Agents given the numbers as rules produced cuts the owner rejected twice.
- Read the sections that default to a rule as well as the ones that need a choice. Hymns with only 8- or 10-line sections were once left on 4+4 and 5+5 unread, and 239 was wrong for that reason.
- Split long lines before cutting slides, because cutting slides first would have to be redone.
- Verify with a script that only line breaks and blank lines changed (compare the non-blank text, headers and section labels with the last commit), that no lyric line ends in a bare colon, and that no slide is over 6 lines.
- Commit a restore point before any large pass. Do not commit or push the result until the owner has looked at it.
- Record corrections here as soon as they are given.

## State at 2026-11-29 (update or delete when stale)

- The layout was rebuilt from commit `3aaca7e` (the last commit: the 6-line slide rule, before any long line was split) by reading each hymn. The result is uncommitted in the working tree. 001 and 185 are the owner's own layouts and were kept byte-for-byte.
- Pipeline used: split lines of 39+ characters (judging 35 to 38), harmonise verses that came out two or more lines apart, then decide every section of 7 or more lines by reading (no 4+4 or 5+5 defaults), then eight independent reviewers read all 697 hymns and their clear fixes were applied.
- A second review pass resolved the reviewers' leftover notes (joins of fragment lines, a few re-flows, and slide shapes after joins). Wording was compared with the printed pages for the doubtful cases; the only wording changes against `3aaca7e` are 331 ("And shield my soul from sin.") and 481 ("Beside the Syrian sea," and "Interpreted by love."), both taken from the hymnal. Trailing spaces were stripped.
- Result: no slide is over 6 lines (no 7-line slides remain); no slide of 1 or 2 lines inside a longer section; about 4,000 slides in all; no line is 40 or more characters, and only 14 lines sit at exactly 39, each reading as one phrase (147, 161, 172, 173, 250, 260, 352, 361, 405, 415, 417, 423). Headers and section labels are unchanged from `3aaca7e`.
- Open items for the owner: about 68 slides end on a colon line that closes a unit; some hymns have verses two or more lines apart because a pair could be joined in some verses but not others (017, 056, 062, 096, 172, 174, 182, 200, 202, 212, 291, 336, 396, 442, 446, 451, 471, 507; 069, 311 and 578 come from echo lines in the source); about 1,300 lines of 35 to 39 characters stay whole; about 355 lines are two words long (many are natural).

## Header corrections

- `Author:` holds only the words credit: no `Words:` label, no `Music:` part, no Scripture reference. References go in the `scripture` column of `hymn-metadata.csv`. Proclaim's text import ignores a `Tags:` header (tested 2026-11-29), so do not add one.
