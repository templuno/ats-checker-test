# ATS checker test files

Three resumes used to test a free ATS resume checker against the parsing defects that actually break a resume. Test run on 14 December 2026, published by [Templuno](https://www.templuno.com/p/the-check.html).

Same person, same work history, three different file constructions:

| File | What it tests |
| --- | --- |
| `jordan-ellis-clean.pdf` | One column, plain bullets, text everywhere. The control. |
| `jordan-ellis-two-column.pdf` | A Word table layout: the date range sits in the left cell, the title and bullets in the right cell. |
| `jordan-ellis-skills-image.pdf` | The Skills section is a picture, so the heading survives extraction and the content does not. |

## Reproduce it

1. Open https://www.templuno.com/p/the-check.html
2. Attach one file, run the check, note the score and the fixes it prints.
3. Attach the next file and compare.

## Results on 14 December 2026

| File | Before the fix | After the fix |
| --- | --- | --- |
| `jordan-ellis-clean.pdf` | 77, with a false "strip the tables" warning and "0 of 17 bullets open with an action verb" | 92, no false warnings, 89% of bullets counted as opening with a verb |
| `jordan-ellis-two-column.pdf` | 77, nothing flagged | 68, flagged as a column layout, with the date-before-title rows counted |
| `jordan-ellis-skills-image.pdf` | 67, flagged as an empty Skills section | 72, same flag, wording unchanged |

The before column is the checker as it stood that morning. The after column is the same checker the same evening, after three fixes: bullet characters in the PDF text layer are normalised instead of being read as words, date-before-title rows are detected as a table layout, and a section heading with no readable content under it is scored as missing.

This is a test of one tool on three files, not a survey of ATS software. Scores are heuristic and the tool says so on the page.
