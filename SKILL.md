---
name: 'web-design-skill'
description: 'Audit and improve web pages: hierarchy, spacing, controls, forms, logos at tile size, and accessibility at real widths'
---

# Web Design Skill — Pages That Explain Themselves

Good web design is mostly the absence of friction: the visitor knows
what the page is, what matters on it, and what to do next, without
being taught. This skill audits a page against that standard and
fixes what blocks it, in order of damage rather than decoration.

The wording is an original rewrite for Muse work; the source it
learned from is credited in `CREDITS.md`.

## When a page needs a design audit, not a redesign

- A launch is near and the page has only ever been seen by its maker.
- Users cannot find the main action, or find three competing ones.
- Buttons, forms, and navigation feel inconsistent from screen to
  screen, so every page must be learned again.
- Dense dashboards — account grids, provider lists, settings — have
  grown by accretion and no longer scan.
- Accessibility is suspected but never actually checked.
- A full redesign is the expensive answer; audit first, because most
  pages need five fixes, not a new identity.

Agree the scope before touching anything: which pages, which widths,
whether findings come back as a list or as applied changes, and who
approves before anything public changes.

## The five-second hierarchy test

Show the page briefly and ask what it is, why it matters, and what to
do next. If the answers are fuzzy, hierarchy is the first fix: one
clear heading, one primary action per view, supporting content visibly
quieter. Size, weight, colour, and position should agree about what
is important; when everything shouts, nothing is heard. Decorative
hero content that pushes the main action below the fold is not
hierarchy, it is hiding.

## Spacing, alignment, and dense dashboards

Consistent gaps quietly signal quality, and inconsistent ones make
even correct content look broken. Audit the spacing scale, edge
alignment, and grouping: related controls sit close, unrelated ones
get air. In dense grids, cards must line up, names must never be
truncated into nonsense no matter how many accounts exist — wrap to
two lines or shrink gracefully — and rows of actions should sit at
the same height so the eye can travel in straight lines. Beauty that
makes the app heavy loses: prefer cheap CSS polish over heavy
animation, and keep transitions short.

## Controls that confess what they do

Buttons look clickable, links look like links, and the primary action
is distinguishable from the secondary without reading both labels.
Hover, focus, active, and disabled states all exist and differ
visibly; keyboard focus is never removed for tidiness. Touch targets
are large enough for thumbs, destructive actions are separated from
routine ones and ask for confirmation, and a disabled control
explains itself — through a hint or tooltip — instead of sitting
grey and silent. A button that does nothing decorative is worse than
no button: it teaches users that the interface lies.

## Forms, status labels, and honest empty states

Labels stay visible while typing; placeholder text is a hint, never
the only label. Errors are specific, appear beside the field, and
never clear what the user already entered. Success is confirmed in
words, not only by a colour change. Status labels tell the truth: an
account is "connected" only after real verification, a proxy is
"unverified" until tested, and an empty state says what is missing
and how to add it instead of showing a blank void or fake sample
data. Honesty is a design element, not a footnote.

## Logos and brand marks at tile size

Every service logo must be the true original mark, in its real brand
colours, clear and readable at the small size where it actually
appears — checked at tile size, not at the size of the source file.
The product's own icon, not merely its parent company's mark. Blurry,
stretched, recoloured, or letter-tile substitutes are defects to fix,
not style choices, and they stay fixed in every menu, not only the
one that was screenshotted. Logo tiles keep a consistent background
in light and dark themes so marks never drown.

## Widths, keyboard, and enlarged text

Review at phone, tablet, and desktop widths, and at the narrow window
widths real users actually run, including half-screen. Walk the page
with keyboard only: every action reachable, focus always visible,
order logical. Enlarge text and confirm nothing overlaps, clips, or
hides its own label. Zoom must fill the available space rather than
shrinking the layout into a corner. A page checked at one size on
one monitor has been checked at one size on one monitor.

## Design traps in account-manager interfaces

- The main action buried under decorative content or a wall of cards.
- Truncated account names that get worse as accounts multiply.
- Fat, shouty buttons that make dense cards look clumsy; slim,
  proportionate actions scan better and age better.
- Low-contrast muted text carrying information that actually matters.
- Status colours used decoratively, so green stops meaning verified.
- Reviewing only the happy path: empty, error, loading, and
  disconnected states are where trust is won or lost.
- Approving a screenshot instead of the rendered page at real size.

## Audit gate before calling a page ready

- [ ] Five-second test passes: what, why, and next action are clear
- [ ] Spacing, alignment, and card heights are consistent
- [ ] No name or label is truncated at any tested width
- [ ] Focus, hover, error, disabled, and empty states all work
- [ ] Logos are the true marks, sharp at tile size, in every menu
- [ ] Status labels match verified reality, never decoration
- [ ] Phone width, keyboard-only, and enlarged text all checked

## Worked example: AkunHub proxy settings, reviewed end to end

The settings page must answer at a glance: is a proxy active, for
which account, in which country, and is it verified? The audit finds
the status label sitting far from the toggle it describes, so the two
are grouped; the country selector keeps its label visible instead of
relying on placeholder text; and the save action becomes the single
primary button while test-connection sits secondary beside it.
Crucially, an untested proxy reads "not yet verified" with latency
shown as unavailable rather than invented — the design never implies
a working tunnel that has not been proven. The page is then checked
at half-screen width, where the account name wraps to two lines
instead of clipping, and by keyboard, where focus travels toggle,
country, test, save in that order. Findings come back as a short list
with the applied fixes marked, and anything awaiting the user's own
screen check is named as such.

## Sending the findings back

Report fixes in damage order, with the width and state each was
verified at. Separate what was changed from what is merely proposed,
and never claim a page is ready because it looked right in one
screenshot. Interface text for the user stays in Bahasa Indonesia;
GitHub documentation about the design stays in English.
