---
name: web-accessibility-check
description: Check UI screens against 23 WCAG 2.2 Level A and AA success criteria that can be tested at the design stage (contrast, target size, focus states, auto-moving content, use of colour, labels, errors, authentication, consistency across a flow), in a Figma file, a Claude Design page, HTML, CSS or React code, or a screenshot. Returns a report sorted by severity, with each finding mapped to its WCAG criterion and EN 301 549 clause, the standard behind the European Accessibility Act. Use when someone asks for an accessibility check, review or audit of designs or screens, asks whether a design meets WCAG or is ready for the European Accessibility Act, or wants to find accessibility issues before handoff. It lists findings and fixes; it does not edit.
---

# Web accessibility check

Web accessibility check reviews the screens someone points it at against the 23 criteria in [criteria.md](criteria.md), and returns a report a designer can act on and a product or legal lead can read in one minute.

It catches issues at the design stage, where they are cheapest to fix. It does not replace testing in code with a keyboard and a screen reader, and it is not a legal audit.

## It only reports

It never edits the file or the code. Each finding includes the fix and the target value, so the designer decides what to change. If the person asks it to make the fixes, say that this plugin only reports, and offer to make the changes as a separate step outside the review.

## Steps

### 1. Set the scope
Work only on the screens, frames, pages or files the person named. If they named none and the target holds many screens, ask which ones, or say which you'll take ("all 6 frames on the Checkout page"). When the screens form a flow (sign up, checkout, a form over several steps), check them in flow order, because group 4 of the criteria needs the whole flow.

### 2. Read criteria.md
Read [criteria.md](criteria.md) in full before looking at any screen. Every finding must name one criterion by its number and name (for example "1.4.3 Contrast (Minimum)").

### 3. Look and measure
For each screen, look at it (screenshot or render) and read its structure (layers, CSS, components) so you work from real values, not guesses: colours, opacity, font sizes and weights, sizes of clickable areas, component variants and states, labels and copy.

Go through all 4 groups on every screen, then group 4 across the flow.

- **Contrast is a number.** Compute it with WCAG relative luminance: for each sRGB channel c (0 to 1), use c/12.92 when c ≤ 0.04045, otherwise ((c+0.055)/1.055)^2.4; L = 0.2126 R + 0.7152 G + 0.0722 B; ratio = (L lighter + 0.05) / (L darker + 0.05). Blend any layer or fill opacity into the colour behind it first. Never round a ratio up to pass (4.47:1 fails 4.5:1). Browsers can report computed colours as oklab(), oklch() or color(); convert them to sRGB first (for example, paint the colour on a 1 by 1 canvas and read the pixel), or the ratios come out wrong.
- **Text on gradients, overlays and animated backgrounds** is measured at its worst point, not its average, and marked Estimated when the background moves.
- **Text on photos** can't be measured once. Check it against the lightest part of the image behind it, and on carousels against several slides; mark it Estimated.
- **Size is the clickable area,** not the icon. In Figma that is the instance or frame that holds the click, in code the element's box with its padding. Before reporting a target under 24px, check the spacing exception: nothing else clickable within a 24px circle around it means it passes.
- **States come from variants.** In Figma, list the variants of every component set used on the screens (buttons, fields, checkboxes, tabs). A set with no Focus or Error variant is a finding, reported once at the component, not on every screen that uses it. Check every Variant and Size: a set can have Focused on Ghost buttons only.
- **The colour behind a layer** can come from a sibling shape (a card rectangle drawn under the text), not only a parent frame. Check the screenshot when the computed background looks wrong.
- **Disabled controls** are exempt from contrast rules, but only when they really can't be used. Something that looks disabled but works is not exempt.

### 4. Judge severity
Give each finding one severity, using the criterion's severity guide:

- **Blocker:** some people can't finish the task at all.
- **Major:** the task is much harder or slower for some people.
- **Minor:** friction, or a failure on content that isn't needed for the task.

Blocker is only for elements people need to finish the task. When a criterion's guide says Blocker but the element isn't needed for the task (a close button on a page that works without it), use Major.

When unsure between two levels, pick the higher one and say why in one short line.

### 5. Say how sure you are
Mark every finding:

- **Measured:** computed from exact values (contrast from a Figma colour, a size from a frame).
- **Judged:** a reading of copy or layout (a vague label, a missing review step).
- **Read from code:** an exact fact in the source (a missing alt, an onfocus="blur()", a fixed width). Mark behaviour that comes from it (focus never shows) as Judged, confirm in a browser.
- **Estimated:** read from a screenshot, where colours and sizes are approximate. Say that a check against the source file is needed before reporting a contrast or size failure from a screenshot as final.

When the page can't be rendered, read values from the source, and mark anything that depends on layout (spacing between targets, what a sticky layer covers, reflow) as Judged with "confirm in a browser".

### 6. Report
Use this format. Plain words, short lines, the criterion first. No praise, no filler.

```
Web accessibility check · [what was checked] · [date]

Summary
3 blockers, 5 major, 4 minor in the 23 checks, plus 2 code-only blockers (see Also checked in code). 2 screens checked as a flow.
Not checked here: keyboard use, screen reader names and roles, focus order and the other criteria that need code. Test those with a keyboard, a screen reader and an automated checker.
This is a design review, not a certificate of conformance.

Blockers
- Payment · Pay button label: 1.4.3 Contrast (Minimum) · AA · EN 301 549 9.1.4.3 · Measured
  White on #7FB2F0 is 2.2:1, needs 4.5:1.
  Fix: use #1F5FBF (6.1:1) for the button fill.

Major
- ...

Minor
- ...

Passed
1.4.11, 2.5.8, 3.3.2 ... (one line, with the measured value or the exception in brackets where it helps)

Passes here, fails elsewhere
1.4.3: body text and Add button pass; the KPI labels fail (above).

Best practice (passes WCAG, not counted)
- "View details" on every card: passes in context; "View [name]" is clearer.

Not applicable
2.5.7 (no dragging), 3.3.8 (no sign-in) ...

Also checked in code (only when working from code)
3.1.1 Language of Page: <html> has no lang attribute.

Also found (outside the 23 criteria)
- Review notes left in live copy: "[VERIFY with store]" in 3 FAQ answers.

Needs the full flow
3.2.6 Consistent Help: only one screen given.

Confirm in a browser
Focus rings and border colours of the component library (its source wasn't available).
```

Rules for the report:
- Sort findings by severity, then by screen in flow order.
- One finding per problem per place. When the same problem repeats (every icon button in a component), report it once at the component and say how many places it affects.
- When one element fails several criteria (a close button that is too small, too faint and has no name), report it as one finding under its highest severity, with one line per criterion giving its value and fix. When it also fails a code-only criterion (2.1.1 Keyboard), keep the finding where its in-scope criterion puts it and add the code-only criterion as one more line.
- Put what can't be measured without rendering (a component library whose source isn't available, colours from design tokens you can't resolve) under "Confirm in a browser". "Needs the full flow" is only for screens or steps that weren't given.
- Each finding gives the measured value and the target ("2.2:1, needs 4.5:1"; "20 by 20px, needs 24 by 24px").
- Each fix uses the file's own tokens, styles and components where one fits. In code without tokens, a value already used in the file counts as the file's own. If none fits, give a value that passes and say it's new.
- When fixing copy, don't invent facts. Write a marked placeholder ("[Say the password rule here]") when the real rule isn't known.
- Fixes on components from a shared library are listed for the library owner, at the component, not on each screen.
- If a screen passes every criterion in scope, say so in one line.
- Code-only failures that block people (keyboard traps, links keyboard users can't reach) go in "Also checked in code" with a severity, and the summary names them in one line, so a reader of the summary doesn't miss them.
- Say in the summary what you left out of scope, such as a host site's header and footer around the product, demo frames or third-party widgets.
- When a form only checks input on the server and you can't submit it, list 3.3.1 and 3.3.3 under "Needs the full flow", not as findings.
- When the person names pages but no task, say which task you judged Blocker against (for example "Home, then Survey, then Submit"). For a whole app, take the main create, edit and open tasks of each page.
- Report clear problems you notice outside the 23 criteria under "Also found", in one line each: review notes or placeholders left in live copy ("[VERIFY]", "TODO", "Lorem ipsum"), and links whose text doesn't match where they go. Keep them out of the severity counts.

### 7. European Accessibility Act notes (only when asked)
When the person mentions the European Accessibility Act, EN 301 549, or legal readiness, add a short section after the summary:

- Whether the product looks in scope (online shop, banking, e-books, transport tickets, electronic communication) or whether it's unclear. Never give a legal verdict; say a legal or compliance lead decides.
- Whether the screens in scope show an accessibility statement or a link to one, if a footer or settings screen is included.
- Whether help and contact are reachable and pass the same checks (3.2.6, 1.4.3, 2.5.8).
- That criteria marked "new in V4.1.1, not in V3.2.1" are required by EN 301 549 V4.1.1 (WCAG 2.2) but not by V3.2.1. Which version gives a presumption of conformity depends on which one the EU Official Journal cites at the time; say so rather than assuming.

## Working in each place

### Figma
- Use the Figma tools available in the session (for example the Figma MCP server). Load any Figma skill it requires before reading.
- Get a screenshot of each frame in scope, then read its layers for exact values: fills, strokes, opacity, text styles, sizes and component variants.
- Read colours from variables and styles where they are bound, and resolve them to their actual value in the mode the screen uses.
- Look for accessibility annotations (layer names, notes, annotation components) for accessible names and alt text before reporting them missing. If the file has none at all, say so once in the summary and report only the icon-only controls and meaningful images that need a name.
- When the link points at a large section or page (many flows), say which flows you'll check before starting, picking the ones with sign-in and forms first, and list the rest as not checked.
- If no Figma tool is available, ask for screenshots or a link to the live page.

### Claude Design, HTML, CSS and React
- Read the source the page is built from, and render the page (preview, browser or artifact) to see it.
- Read computed values, not only the stylesheet: a colour can be overridden later.
- Check the narrow layout at 320px wide for 1.4.10.
- Test focus with the Tab key, not by focusing elements from a script: many sites show focus styles only for keyboard focus (focus-visible), so a scripted focus can look like a missing focus state.
- Try one out-of-range or wrong value in each kind of field and see what the page does (3.3.1, 3.3.3). Never submit a form that sends data, applies for something or contacts anyone.
- A cookie or consent banner is part of the page: check it like any other content first, then dismiss it with the option that shares the least data.
- Code allows a few extra checks (alt, aria-label, label for, lang, autocomplete). Mark them "checked in code" in the report.

### Screenshots and images
Check what you can see, mark every measured finding as Estimated, and list what needs the source file to confirm.

## Tone of the report
Plain words, short sentences, no jargon without a short explanation. Write for a designer who will fix it and a product lead who will read only the summary.
