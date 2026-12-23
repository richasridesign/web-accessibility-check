# Web accessibility check: the criteria

The 23 WCAG 2.2 Level A and AA success criteria this plugin checks at the design stage: in a Figma file, a Claude Design page, HTML or React code, or a screenshot.

Each criterion has:
- **Level:** A or AA
- **EN 301 549:** the matching clause in EN 301 549, the European standard behind the European Accessibility Act. Web clauses follow the WCAG number (clause 9.1.4.3 is criterion 1.4.3). V4.1.1, published on 2 September 2026, brings in WCAG 2.2. V3.2.1 (WCAG 2.1) was still the version cited in the EU Official Journal in late 2026, with V4.1.1 expected to replace it. The six criteria new in WCAG 2.2 are marked "new in V4.1.1, not in V3.2.1".
- **Rule:** what it asks, in plain words
- **Why:** who it helps
- **Check:** how to find it in a design
- **Fix:** what to change
- **Severity guide:** when a failure is usually a Blocker, Major or Minor

The rules are written in plain words from WCAG 2.2 and W3C's "Understanding WCAG 2.2". When a case is unclear, the official text wins.

23 criteria in 4 groups.

---

## 1. Measured

These are numbers. Compute them from real values, never judge by eye.

### 1.4.3 Contrast (Minimum)
- **Level:** AA
- **EN 301 549:** 9.1.4.3
- **Rule:** Text has a contrast ratio of at least 4.5:1 with its background. Large text needs 3:1. Large means at least 24px regular, or at least 18.66px bold (18pt and 14pt).
- **Why:** People with low vision, older eyes or a phone in sunlight can't read faint text.
- **Check:** For every text layer, take its colour and the colour directly behind it. Blend any opacity into the background first. Compute the ratio with WCAG relative luminance. Check placeholder text, helper text, disabled-looking but active text, text on images, text inside images of text (read the pixels), text on coloured tags, and the hover, focus and selected states of text: a link that passes in its default state can fail on hover.
- **Fix:** Darken the text or lighten the background until it passes. Pick the nearest colour from the file's own tokens that passes.
- **Exceptions:** logos, purely decorative text, text in inactive (disabled) controls, and text that is part of a picture with other important content.
- **Severity guide:** Blocker on primary actions, form labels and error messages. Major on body text. Minor on secondary meta text that is still above 3:1.

### 1.4.11 Non-text Contrast
- **Level:** AA
- **EN 301 549:** 9.1.4.11
- **Rule:** The parts people need to see to find and use a control (input borders, checkbox and radio outlines, toggle tracks, icon-only buttons, focus rings) and the parts of charts and icons needed to understand them have at least 3:1 contrast with what's next to them.
- **Why:** A field with a pale grey border is invisible to many people, so they can't tell where to type.
- **Check:** Measure input and control borders against the background, icon-only buttons against their background, focus indicators against the colours around them, selected versus unselected states, and chart lines or segments that carry meaning.
- **Fix:** Darken the border, icon or indicator. If a control's shape is only shown by a pale fill, add a border that passes.
- **Exceptions:** inactive controls, and controls the browser draws without any styling.
- **Current page in navigation:** when the selected item is shown only by a faint tint but the page heading also names the page, report it as Minor.
- **Sliders and charts:** a slider's thumb must pass. Its track needs to pass only when the track is the only way to see the value or the range; a pale unfilled track beside a value field is Minor. A chart or progress bar whose meaning is also given in text ("75 %", "Limit 90 %") doesn't need its graphic parts to pass.
- **Severity guide:** Blocker when the only thing showing a field or button is a failing border. Major for focus rings and states. Minor for decorative icons beside text.

### 2.5.8 Target Size (Minimum)
- **Level:** AA
- **EN 301 549:** 9.2.5.8 (new in V4.1.1, not in V3.2.1)
- **Rule:** Things people click or tap are at least 24 by 24px. A smaller target passes if a 24px circle centred on it doesn't overlap another target or another target's circle.
- **Why:** People with tremors, limited dexterity or a phone in one hand miss small targets and hit the wrong one.
- **Check:** Measure the clickable area (not just the visible icon) of icon buttons, close buttons, checkboxes, pagination numbers, tag remove buttons and table row actions. For small ones, check the spacing to the next target.
- **Fix:** Grow the clickable area to at least 24px (padding around the icon is enough), or space small targets apart.
- **Exceptions:** links inside a sentence, targets whose size is essential (a map pin), browser-drawn controls (only when the author hasn't changed their size or font), and a small target that has a same-function target elsewhere on the page that passes.
- **Severity guide:** Major for close, delete and primary actions. Minor elsewhere.

### 2.4.11 Focus Not Obscured (Minimum)
- **Level:** AA
- **EN 301 549:** 9.2.4.11 (new in V4.1.1, not in V3.2.1)
- **Rule:** When an item gets keyboard focus, it is not completely hidden by things the page itself puts on top: sticky headers and footers, cookie banners, chat buttons, toasts.
- **Why:** Keyboard users lose track of where they are when focus moves under a sticky bar.
- **Check:** Find sticky or fixed layers, including floating contact or chat buttons. Look for screens or scroll states where a focusable item would sit fully under them, at desktop width and at 320px, where a floating button covers much more of the page. Flag cookie banners and side sheets that don't close and don't take focus. In code, scroll-padding-top equal to a sticky header's height is the usual fix, so check for it before reporting.
- **Fix:** Add scroll padding equal to the sticky layer's height, make small banners dismissible, or move the layer so it doesn't cover content.
- **Severity guide:** Major. Blocker when the covered item is needed to finish the task.

### 1.4.10 Reflow
- **Level:** AA
- **EN 301 549:** 9.1.4.10
- **Rule:** Content works at 320px wide (the same as 400% zoom on a 1280px screen) without scrolling sideways, except for content that needs two dimensions, like data tables, maps and diagrams.
- **Why:** People with low vision zoom in a lot. Content that needs scrolling both ways is very hard to read.
- **Check:** Does the design have a narrow (phone) layout for each screen in scope? In that layout, is anything cut off, fixed wide, or overlapping? Do long words, codes or emails break lines?
- **Fix:** Add or fix the narrow layout: stack columns, wrap rows, let text wrap. If no narrow layout exists, list it as a finding for each screen.
- **Severity guide:** Major when no narrow layout exists. Blocker when content or actions are cut off with no way to reach them.

---

## 2. Component states

These need the component's states (variants in Figma, CSS states in code). A design with no state shown is a finding.

### 2.4.7 Focus Visible
- **Level:** AA
- **EN 301 549:** 9.2.4.7
- **Rule:** Everything people can reach with a keyboard shows a visible focus indicator.
- **Why:** Keyboard and switch users need to see where they are, the way mouse users see the pointer.
- **Check:** Every interactive component (buttons, links, inputs, checkboxes, tabs, cards that are clickable, menu items) has a focus state, and that state looks different from Default and Hover. Watch for focus styles removed in CSS (outline: none with nothing in its place) or by script (onfocus="blur()"), and resolve which focus rule actually wins (specificity and !important) before calling a focus style present.
- **Fix:** Add a focus state: a ring or outline that passes 1.4.11 (3:1 against the colours around it). Add it in the component, not per screen.
- **Severity guide:** Blocker when there is no focus state at all on the main actions. Major for components with a focus state too faint to see.

### 1.4.1 Use of Color
- **Level:** A
- **EN 301 549:** 9.1.4.1
- **Rule:** Colour is never the only way to show meaning, state, an action or a difference.
- **Why:** About 1 in 12 men and 1 in 200 women have a colour vision deficiency. Screen readers don't read colour either.
- **Check:** Status shown only by a coloured dot or text colour (red for failed, green for done). Errors shown only by a red border. Links inside body text with no underline that differ only by colour. Charts where the legend is colour only. Required fields marked only by colour.
- **Fix:** Add a second cue: a label, an icon, an underline, a pattern or a text prefix. For inline links, underline them.
- **Inline links:** a link with no underline passes only if its colour has at least 3:1 contrast with the body text around it and it gains an underline or another visual cue on hover and focus. Below 3:1, or with no cue on hover and focus, it fails.
- **Severity guide:** Errors shown only by colour use the 3.3.1 guide, so both criteria give the same severity. Major for statuses and links. Minor for decorative colour coding repeated in text nearby.

### 1.4.13 Content on Hover or Focus
- **Level:** AA
- **EN 301 549:** 9.1.4.13
- **Rule:** Content that appears on hover or focus (tooltips, hover cards, sub menus) can be dismissed without moving the pointer or focus (for example with Esc), can be hovered without disappearing, and stays until it is dismissed or no longer relevant.
- **Why:** People who zoom in need to move the pointer onto a tooltip to read it. People with low vision need it to stay.
- **Check:** Find tooltips, hover cards and pop-overs. Is there a gap between the trigger and the bubble that would close it? Does it cover content with no way to close it? Is important information only in a tooltip?
- **Fix:** Note that the tooltip must stay open while hovered and close on Esc. Move must-know information out of the tooltip into the page.
- **Severity guide:** Major when the only copy of needed information is in a hover. Minor otherwise.

### 3.3.1 Error Identification
- **Level:** A
- **EN 301 549:** 9.3.3.1
- **Rule:** When an input error is found automatically, the field in error is identified and the error is described in text.
- **Why:** People who can't see colour, and screen reader users, can't fix an error they can't find.
- **Check:** Every form has an error state. In it, the field is marked with more than colour, and a text message near the field says what is wrong. For long forms, a summary at the top lists the errors. Also check what happens to a value outside the allowed range (common in calculators): a field that silently replaces it (99 years becomes 30) with no message fails, because people don't notice their input changed.
- **Fix:** Add the error state with a text message under or above the field and an icon. If the form has none, list it as a finding.
- **Severity guide:** Blocker when no field in the form ever shows error text (red borders only). Major when some fields show text and others only colour, or when the field in error isn't named.
- **Split with 3.3.3:** 3.3.1 covers whether the field and the error are identified. Whether the message says how to fix it belongs to 3.3.3, so a vague message is one 3.3.3 finding, not two.

### 2.5.7 Dragging Movements
- **Level:** AA
- **EN 301 549:** 9.2.5.7 (new in V4.1.1, not in V3.2.1)
- **Rule:** Anything done by dragging can also be done with single clicks or taps, unless dragging is essential.
- **Why:** People using a head pointer, eye tracking or a shaky hand can click but can't hold and drag.
- **Check:** Find reorderable lists, kanban boards, sliders, range pickers, drag-to-upload areas and map panning. Is there a click alternative (move up and down buttons, a menu, tapping a point on the slider, a Browse button)?
- **Fix:** Add the alternative: arrow buttons or a "Move to" menu for reordering, plus and minus buttons or a number field for sliders, a Browse files button for upload.
- **Severity guide:** Blocker when dragging is the only way to finish the task. Major otherwise.

### 2.2.2 Pause, Stop, Hide
- **Level:** A
- **EN 301 549:** 9.2.2.2
- **Rule:** Anything that moves, blinks or scrolls on its own, starts automatically, lasts more than 5 seconds and sits beside other content has a way to pause, stop or hide it. Content that updates on its own (live scores, tickers, feeds) can be paused, stopped, hidden or set to update less often.
- **Why:** Movement pulls attention away from what people are reading. People with attention, reading or vestibular difficulties can't focus on the page, and people who read slowly or use magnifiers miss slides before they can read them.
- **Check:** Find carousels and sliders that advance on their own, auto-playing video or animation, marquees and tickers, blinking badges, and feeds that refresh themselves. Is there a visible pause or stop control? In Figma, check the component for an autoplay note and a pause button state; in code, watch the page for 10 seconds without touching it.
- **Fix:** Add a visible pause button (and play to resume), or don't advance automatically. Stop the movement when the pointer hovers or keyboard focus enters it, as well as when pause is pressed. Animations that run once and stop within 5 seconds are fine.
- **Exceptions:** movement that is essential to the activity (a progress spinner while loading, a live video someone started).
- **Severity guide:** Major for an auto-advancing carousel or auto-playing video with no pause. Blocker when the moving content holds something people need to act on (a slide with the only link to an offer) and moves away before they can reach it. Minor for subtle endless motion in a small area that doesn't sit next to text people read (a pulsing status dot). Animations that stop on their own within 5 seconds pass.

---

## 3. Copy and content

These are about words and labels. Read the copy, not only the layout.

### 1.1.1 Non-text Content
- **Level:** A
- **EN 301 549:** 9.1.1.1
- **Rule:** Images, icons and controls that carry meaning have a text alternative that serves the same purpose. Decorative images are marked as decorative.
- **Why:** Screen reader users hear the text alternative instead of seeing the image.
- **Check:** Icon-only buttons (close, search, menu, more, edit). Images that carry information (charts, product photos, diagrams). In Figma, look for annotations or layer names giving the accessible name. In code, check alt and aria-label.
- **Fix:** Add a short name for each icon-only button ("Close dialog", "Edit address"), alt text for meaningful images, and mark decorative images as decorative. In Figma, add the name as an annotation for developers.
- **Severity guide:** Blocker for icon-only buttons with no name on a main path. Major for meaningful images. Minor for decorative images not marked.

### 1.3.3 Sensory Characteristics
- **Level:** A
- **EN 301 549:** 9.1.3.3
- **Rule:** Instructions don't rely only on shape, colour, size, position or sound.
- **Why:** "Click the green button" or "see the panel on the right" means nothing to a screen reader user or someone using a zoomed or narrow layout.
- **Check:** Read helper text, empty states, onboarding and error copy for words like right, left, above, below, round, green, red, icon, "the button below".
- **Fix:** Name the thing: "Select Continue" instead of "Click the green button".
- **Severity guide:** Major when the instruction is needed to go on. Minor otherwise.

### 2.4.4 Link Purpose (In Context)
- **Level:** A
- **EN 301 549:** 9.2.4.4
- **Rule:** People can tell where a link goes from its text, or from its text plus the sentence, paragraph or table cell it sits in.
- **Why:** Screen reader users often list all links on a page. "Learn more, Learn more, Click here" tells them nothing.
- **Check:** Links and link-style buttons that read "Learn more", "Read more", "Click here", "Here", "View", "Details", especially when several on one screen read the same but go to different places.
- **Fix:** Name the destination: "Learn more about pricing", "View invoice 2041". If the visible text must stay short, note an accessible name for developers.
- **Severity guide:** Major when identical links go to different places and nothing around them (sentence, paragraph, list item, table cell) says where. When the surrounding text makes each destination clear, it passes WCAG: list it under "Best practice", not as a finding, so it doesn't count. Minor for a single vague link with clear context.

### 2.4.6 Headings and Labels
- **Level:** AA
- **EN 301 549:** 9.2.4.6
- **Rule:** Headings and labels describe the topic or purpose of what they introduce.
- **Why:** People scan headings to find their way, and labels to know what to enter.
- **Check:** Vague headings ("Overview", "Section 1", "Misc") that don't say what's below. Labels like "Name" when first and last name are separate, "Date" without saying which date, "Value" or "Field 1".
- **Fix:** Rewrite to say what it is: "Billing address", "Start date". Keep it short.
- **Severity guide:** Major for form labels, and for table column headers that are the only label for their values. Minor for other headings.

### 3.3.2 Labels or Instructions
- **Level:** A
- **EN 301 549:** 9.3.3.2
- **Rule:** Every input has a label or instructions, and fields with a format or a requirement say so up front.
- **Why:** Placeholder text disappears when people start typing, so people with memory or attention difficulties lose the label.
- **Check:** Fields that use placeholder text as the only label. Required fields that aren't marked. Fields with a format (dates, phone numbers, passwords with rules) or limits (minimum and maximum amount, years, rate) that don't show it before typing. Groups of radios or checkboxes with no question above them.
- **Fix:** Add a visible label above or beside the field. Mark required fields (an asterisk plus a note that it means required, or the word "required"). Show the format as helper text below the label.
- **Severity guide:** Blocker for fields labelled only by placeholder on a main form. Major for unmarked required fields and missing formats.

### 3.3.3 Error Suggestion
- **Level:** AA
- **EN 301 549:** 9.3.3.3
- **Rule:** When an error is found and the fix is known, the message says how to fix it, unless that would weaken security.
- **Why:** "Invalid input" makes people guess. Guessing is hardest for people with cognitive disabilities.
- **Check:** Error messages like "Invalid", "Error", "Wrong format", "Something went wrong" with no next step.
- **Fix:** Say what's wrong and what to do: "Enter a date like 31/12/2026", "Password needs at least 8 characters". When the real rule isn't known, write a marked placeholder ("[Say the rule here]") instead of guessing.
- **Severity guide:** Major.

---

## 4. Across a flow

These need more than one screen. When only one screen is given, check what you can and say the rest needs the full flow.

### 3.2.3 Consistent Navigation
- **Level:** AA
- **EN 301 549:** 9.3.2.3
- **Rule:** Navigation repeated on several pages keeps the same relative order.
- **Why:** People who rely on memory, screen magnifiers or screen readers learn where things are and expect them there.
- **Check:** Compare the main nav, side nav, footer links and tabs across screens. Items should not swap order between pages.
- **Fix:** Use one order everywhere. Items can be added or hidden, but the rest keep their order.
- **Severity guide:** Major.

### 3.2.4 Consistent Identification
- **Level:** AA
- **EN 301 549:** 9.3.2.4
- **Rule:** Things that do the same thing are named and shown the same way across pages.
- **Why:** If Search is a magnifier on one page and "Find" on another, people think they are different features.
- **Check:** Compare labels, icons and names for the same action or feature across screens: Save versus Submit versus Done for the same action, two icons for one action, one icon for two actions.
- **Fix:** Pick one name and one icon per action and use them everywhere.
- **Severity guide:** Minor. Major when it causes a wrong action.

### 3.2.6 Consistent Help
- **Level:** A
- **EN 301 549:** 9.3.2.6 (new in V4.1.1, not in V3.2.1)
- **Rule:** If help (contact details, a contact form, a chat, a help page link) appears on several pages, it is in the same relative place on each.
- **Why:** People who get stuck need to find help quickly, without searching each page again.
- **Check:** Find help links, chat buttons, phone numbers and contact links across screens. Are they in the same place on each (for example always in the footer, or always top right)?
- **Fix:** Put help in one place on every page that has it.
- **Severity guide:** Major.

### 3.3.7 Redundant Entry
- **Level:** A
- **EN 301 549:** 9.3.3.7 (new in V4.1.1, not in V3.2.1)
- **Rule:** Information people already entered in the same process is filled in for them or offered to pick, not asked for again.
- **Why:** Typing the same thing twice is hard for people with memory, motor or cognitive disabilities, and leads to mistakes.
- **Check:** Look along the flow for repeated questions: delivery then billing address, email typed again on a later step, the same details asked in two steps.
- **Fix:** Pre-fill the field, or add a choice like "Same as delivery address".
- **Exceptions:** when entering it again is essential (a memory game), needed for security (confirm a new password), or the old entry is no longer valid.
- **Same-step confirm fields** ("Retype email" next to "Email"): a grey area, since the criterion is about information from earlier in the process. Report it as Minor and Judged, say it's debatable, and suggest showing the email back for checking instead.
- **Severity guide:** Major.

### 3.3.8 Accessible Authentication (Minimum)
- **Level:** AA
- **EN 301 549:** 9.3.3.8 (new in V4.1.1, not in V3.2.1)
- **Rule:** Login and verification don't depend on a cognitive test (remembering a password, solving a puzzle, typing characters from an image, doing maths) unless there is another way, or help with it: paste is allowed, password managers can fill the field, or it's a recognition test of objects or the person's own content.
- **Why:** People with memory, reading or dyslexia-related difficulties can't pass transcription and puzzle tests.
- **Check:** Login, sign up, password reset and two-step screens. Look for text CAPTCHAs, maths puzzles, split code fields that might block paste, "type your password again" with paste blocked, and security questions with no other way in.
- **Fix:** Allow paste and autofill in all password and code fields (one field, or split fields that accept a full pasted code). Offer another way: a magic link, passkeys, or an object recognition check.
- **Severity guide:** Blocker. People who fail it can't get in at all.

### 3.3.4 Error Prevention (Legal, Financial, Data)
- **Level:** AA
- **EN 301 549:** 9.3.3.4
- **Rule:** When an action creates a legal commitment, moves money, or changes or deletes people's stored data, at least one is true: it can be undone, the input is checked and people can fix errors, or there is a review step to confirm before submitting.
- **Why:** A mistake in a payment or a deletion is costly, and some people make input errors more often.
- **Check:** Payment, order, contract, booking, delete and submit screens. Is there a review step, a confirmation, or an undo?
- **Fix:** Add a review screen before submit, a confirmation dialog that names what will happen ("Delete 3 invoices?"), or an undo.
- **Severity guide:** Blocker for payments, legal commitments and permanent deletes of data that's hard to recreate, with none of the three. Major for low-stakes deletes that take a minute to redo (a pending invitation, a draft). Major when only some fields are checked and there is no review or undo. When a review step may sit on another screen that wasn't given, report what the screen shows and list it under "Needs the full flow".

---

## Not checked here

These Level A and AA criteria can't be checked reliably from a design. The report lists them as "test in code", so nobody reads the report as a full audit.

- 1.2.1 to 1.2.5 Audio and video (captions, transcripts, audio description)
- 1.3.1 Info and Relationships (headings, lists and tables in code)
- 1.3.2 Meaningful Sequence
- 1.3.4 Orientation
- 1.3.5 Identify Input Purpose (autocomplete attributes)
- 1.4.2 Audio Control
- 1.4.4 Resize Text
- 1.4.5 Images of Text
- 1.4.12 Text Spacing
- 2.1.1 Keyboard, 2.1.2 No Keyboard Trap, 2.1.4 Character Key Shortcuts
- 2.2.1 Timing Adjustable
- 2.3.1 Three Flashes or Below Threshold
- 2.4.1 Bypass Blocks, 2.4.2 Page Titled, 2.4.3 Focus Order, 2.4.5 Multiple Ways
- 2.5.1 Pointer Gestures, 2.5.2 Pointer Cancellation, 2.5.3 Label in Name, 2.5.4 Motion Actuation
- 3.1.1 Language of Page, 3.1.2 Language of Parts
- 3.2.1 On Focus, 3.2.2 On Input
- 4.1.2 Name, Role, Value
- 4.1.3 Status Messages

When working from code, some of these can be checked too (for example alt text, labels, lang and autocomplete in HTML). Mark any you checked as "checked in code" and leave the rest on this list.

## The European Accessibility Act, in short

- The European Accessibility Act (Directive (EU) 2019/882) has applied since 28 June 2025. It covers products and services such as online shops, banking, e-books, transport tickets and electronic communication, sold in the EU.
- It doesn't list tests of its own. Following the version of EN 301 549 cited in the EU Official Journal gives a presumption of conformity. EN 301 549 brings in WCAG at Level A and AA: WCAG 2.1 in V3.2.1, WCAG 2.2 in V4.1.1. Check which version is cited at the time of the review.
- Services must also publish information on how they meet the requirements (Annex V of the Directive), and their support and help must be accessible.
- Microenterprises providing services are exempt.
- Each country enforces it through its own national law.

This plugin is a design review, not a legal audit or a certificate of conformance.
