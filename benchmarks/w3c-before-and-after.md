Benchmark · W3C Before and After Demonstration (BAD), Home and Survey pages · 22 Dec 2026

Setup
- Answer key: W3C's own annotated lists of issues on the inaccessible Home (10) and Survey (7) pages, 17 in all.
- 13 of the 17 fall inside the plugin's 23 criteria (1.1.1, 2.4.4, 3.3.2, 1.4.1). 4 are code-structure issues outside its scope (reading order of columns, a list not marked up, a long select not grouped for keyboard use, a table built from paragraphs).
- Three blind runs, each separate, given only the plugin's own instructions and criteria, and told not to open W3C's issue pages: broken pages twice (runs A and B), fixed pages once. All worked from source code, without a browser.

Catch rate on the broken pages
| | Run A | Run B |
|---|---|---|
| In scope (13) | 11 (85%) | 12 (92%) |
| Outside scope (4) | 1 | 1 |
| All 17 | 12 (71%) | 13 (76%) |

Missed by both: the headline link that looks like a heading (W3C cites 1.4.8, a AAA criterion, in the annotation and 1.4.1 in its report).
Missed by run A only: survey radio buttons not grouped with fieldset and legend.

Consistency (A vs B)
Same 2 blockers (keyboard focus thrown away on every link by onfocus="blur()"), same core findings. Differences: one severity call (teaser heading contrast Minor vs Major), the header menu label (reported by B, noted in code by A), and the fieldset above.

Beyond the answer key
Both runs found real issues W3C's annotations don't list: focus removed on every link, a hover state at 2.09:1, no narrow layout, a retyped email field, no lang attribute.

False alarms on the fixed pages
0 blockers, 4 major, 2 minor. Of the 6:
- 2 are real by today's WCAG but didn't exist when W3C fixed the site in 2012: no narrow layout (1.4.10, added in WCAG 2.1) and stacked 20px links (2.5.8, added in 2.2).
- 4 are debatable: the current nav item shown only by a light tint (1.4.11), the header menu's hidden label and silent Go button (3.3.2, 3.3.1), the retype email field (3.3.7 on the same step), and Mr./Mrs. radios with no group label (3.3.2).
- No clear false alarms. It also passed every issue W3C fixed (alt text, link text, labels, focus).

Skill changes made from these runs
Not applicable line in the report; a "Read from code" confidence level; link context lowers 2.4.4 to Minor; same-step confirm fields are Minor and debatable; hover and focus states count for 1.4.3; focus removed by script counts for 2.4.7; browser-drawn exception only when unresized; current-page tint is Minor when the heading names the page; code-only blockers named in the summary; out-of-scope wrappers named; server-only validation goes to "Needs the full flow"; the task used for severity is stated.

Caveat
One benchmark site, two pages, built in 2012. A second benchmark on a modern site would make the numbers stronger.
