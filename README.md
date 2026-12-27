# Virginia Law Weekly Staff Record

**Browse it:** <https://uvalawlibrary.github.io/vlw-staff-record/>

A list of everyone printed on the staff of the *Virginia Law Weekly*, the student newspaper of the University of Virginia School of Law, from the paper's mastheads, 1948–2020. It covers 72 volumes and 1,780 issues: 2,399 people in 6,358 posts, by volume and academic year, with the title as printed, a standard title, and a cross-era role.

Compiled by the Arthur J. Morris Law Library.

## What is here

| File | Holds |
|---|---|
| `data/staff.csv` | One row per person, volume and post: person id, name, volume, academic year, position as printed, standard title, role, board, section, first and last issue, number of issues, class year, and every form of the name the paper printed |
| `docs/data/people.json` | The same, grouped by person |
| `docs/data/issues.json` | Every issue: volume, number, date, academic year, and its masthead as transcribed text |
| `docs/data/positions.json` | Each printed title with its standard title and role |
| `docs/m/` | Each issue's masthead as clipped from the printed page (PNG, 700 px wide), shown below the transcription |
| `docs/index.html` | The browsable page |

Issue ids are dates (`vlw-1957-09-26`), because the paper occasionally printed the same volume and number on two issues. Person ids (`vlw-staff-00041`) are stable.

## How it was made

1. The mastheads were located in every issue and transcribed by an open-weight vision model (Gemma 4 31B), run on the University's research computing cluster. On a hand-checked sample of 31 mastheads the model read 99.5% of names letter for letter.
2. Names were grouped into people by rule: a name printed in many issues of a volume outvotes a misreading in one; initials, nicknames and a suffix printed only sometimes still agree; and a person is linked across volumes when the names agree and printed class years don't conflict.
3. Every uncertain match, and every title, was reviewed by Law Library staff.

**Left out:** parody mastheads (the April Fools and other joke issues), joke titles and sections, pseudonymous columns ("Vanguard", "The Raven"), and advisory boards of non-students (the *DICTA* Board of Advisors). Names, titles and class years are given as the paper printed them, including its own misprints; obvious misprints are merged under the correct form, with every printed form kept.

**Not published here:** no full pages, issues or PDFs of the newspaper. The masthead of each issue, as text and as a clipped image, is the only part of the paper reproduced.

## Known limits

- Some issues print no staff names (several years between 1959 and 1985 print only a nameplate), so those years list fewer people.
- Issues missing from the Law Library's holdings, and a few pages missing from scans, leave gaps.
- Machine transcription was reviewed but not checked against the paper copy for every issue; corrections are welcome.

Corrections and questions: the Arthur J. Morris Law Library, University of Virginia School of Law.
