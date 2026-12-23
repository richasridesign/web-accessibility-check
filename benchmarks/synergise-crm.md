Benchmark 2 · Synergise CRM (damienrobson-sage/accessibility-demo), a deliberately inaccessible React app, Dec 2026 · 23 Dec 2026

Setup
- Answer key: the repo README's table of 68 seeded failures across 9 areas (layout, nav, notes, contacts, companies, pipeline, projects, dashboard, team settings).
- 30 of the 68 fall inside the plugin's 23 criteria. 38 are code-structure issues outside its scope (heading levels, captions, landmarks, ARIA names, keyboard handlers, timing, language).
- Blind copy: the source only (49 files), with all 70 "A11Y-FAIL" answer comments stripped and no README or tests. Two separate agents ran the skill from source; neither could open the repo or search the web. The app was not run, because that would mean installing and running third-party code.

Catch rate
| | Run A | Run B |
|---|---|---|
| In scope (30) | 29 (97%) | 28 (93%) |
| Outside scope (38), in "Also checked in code" | 31 | 28 |
| All 68 | 60 (88%) | 56 (82%) |

Missed by both: no phone number format hint on Add contact (3.3.2).
Missed by run B only: project progress bars with no label (1.1.1 / 4.1.2).
Disputed by both: 2 of the key's 1.3.5 items (autocomplete off on contact and invite email fields). Both runs said 1.3.5 doesn't apply because those fields are about other people, not the user, which matches WCAG's wording.

Consistency (A vs B)
Same core blockers in both: focus rings removed globally, content cut off by a 1100px minimum width, unnamed nav icons when collapsed, deals movable only by dragging, "+ Add deal" at 1.73:1, unlabelled deal name and note fields, the bank unlock squares, revoke with no undo. Severity differed on three items: the Add Contact image button (Blocker vs code section), the Assignee field (Blocker vs Major) and Add contact error borders (Major vs Blocker).

Beyond the answer key (real, not planted)
Both runs found issues the README doesn't list and the source doesn't mark: a "Click the blue square" unlock with three near-identical blue squares and no names, all four toast colours failing contrast (2.15 to 3.76:1), chart value labels at 2.8:1, an endless header wave animation with the reduced-motion check commented out, and leftover "Test" / "Sample" headings that end up naming the Revenue section.

False alarms
No fixed version exists for this app, so false alarms can't be scored the way benchmark 1 did. None of the findings checked was wrong on the code.

Skill changes made from these runs
One severity for errors shown only by colour (1.4.1 and 3.3.1 agreed); code-only blockers counted in the summary line; a code-only criterion on an in-scope element stays in the finding as an extra line; a "Best practice" section for links that pass in context (not counted); a "Passes here, fails elsewhere" line; a "Confirm in a browser" section for component libraries and unresolved tokens; whole-app tasks for Blocker judgement; worst-point contrast on gradients and animated backgrounds; low-stakes deletes are Major; column headers that are the only label are Major; endless motion is never Minor by duration; a spacing reminder before reporting small targets.

Both benchmarks together
- W3C BAD (2012, two pages): 11 and 12 of 13 in-scope issues, no clear false alarms on the fixed pages.
- Synergise (2026, React app): 29 and 28 of 30 in-scope issues, 82 to 88% of all 68 including code-level notes.
- Per run, in scope: 85% and 92% on W3C BAD, 97% and 93% on Synergise.
