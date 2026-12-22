# Web accessibility check

A Claude plugin that checks your designs for accessibility before handoff, while issues are still cheap to fix. It works on a Figma file, a Claude Design page, or HTML, CSS and React code. Screenshots get an estimate.

It covers the 23 WCAG 2.2 Level A and AA success criteria that can be tested in a design. Each finding is mapped to its EN 301 549 clause, the European standard behind the European Accessibility Act, so the same report works for a designer and for a product or compliance lead.

## What it does

It works through your screens one by one, then across the flow:

1. Look at each screen and measure it: contrast, clickable sizes, component states, moving content, labels, error messages and copy.
2. Check the flow as a whole: navigation, help, repeated questions, login and review steps.
3. Report each issue with the criterion it breaks, the measured value, the target and the fix.
4. Sort the report by severity: Blocker (some people can't finish the task), Major and Minor.

It only reports. It never edits your file or your code.

## The 23 criteria

| Group | Criteria |
|---|---|
| 1. Measured | 1.4.3 Contrast (Minimum), 1.4.11 Non-text Contrast, 2.5.8 Target Size (Minimum), 2.4.11 Focus Not Obscured (Minimum), 1.4.10 Reflow |
| 2. Component states | 2.4.7 Focus Visible, 1.4.1 Use of Color, 1.4.13 Content on Hover or Focus, 3.3.1 Error Identification, 2.5.7 Dragging Movements, 2.2.2 Pause, Stop, Hide |
| 3. Copy and content | 1.1.1 Non-text Content, 1.3.3 Sensory Characteristics, 2.4.4 Link Purpose (In Context), 2.4.6 Headings and Labels, 3.3.2 Labels or Instructions, 3.3.3 Error Suggestion |
| 4. Across a flow | 3.2.3 Consistent Navigation, 3.2.4 Consistent Identification, 3.2.6 Consistent Help, 3.3.7 Redundant Entry, 3.3.8 Accessible Authentication (Minimum), 3.3.4 Error Prevention (Legal, Financial, Data) |

Six of them are new in WCAG 2.2. Each criterion has a plain-language rule, who it helps, how to check it in a design, how to fix it and a severity guide. Read them all in [criteria.md](skills/web-accessibility-check/criteria.md).

## What it won't do

- Replace testing in code. Keyboard use, screen reader names, focus order and the other criteria that need a running product are listed in every report as "test in code".
- Give a legal verdict. It's a design review, not a certificate of conformance.
- Edit your screens. Each finding comes with the fix, and you decide.
- Touch screens you didn't name.

## Privacy

Web accessibility check is written instructions only. It collects no data and sends nothing anywhere. See the [privacy policy](PRIVACY.md).

## Feedback

Found a criterion applied wrong, or want one added? Open an issue in this plugin's repository.

## Licence

MIT. Made by Richa Srivastava.
