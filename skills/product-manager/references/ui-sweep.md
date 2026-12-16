# UI sweep: see every screen, then take things away

An audit asks what would make the app better across every lens. A sweep asks one narrower question: **what on these screens can go?** It looks at every screen the way a user does, finds noise, and ends with fixes the user can approve as a list. It's the pass to run when an app works but feels busy, after a stretch of feature work, or before handing it to real users.

The default volume is quiet. App screens are tools, so they get as little chrome, copy and color as the job allows. Marketing pages can be loud; app pages can't. If `.agents/design.md` or the spec sets a different volume, follow it and say so in the report.

## Step 1 — Inventory and run it

- List every screen from the router (`app/` routes, a navigation config, or the storyboard), including detail views and settings. The list is the denominator: a sweep that covered 6 of 10 screens says so.
- Run the app locally with sample data that fills each screen, and sign in as a normal user, not an admin with extra panels. Check that sample data is labeled as sample.
- Note the revision and anything you couldn't reach (a screen behind a flag, a state with no fixture).

## Step 2 — Screenshot every screen at two widths

- Capture each screen at 1440 px and 375 px, at 2× scale, before reading any code. Add the states a screen changes into: empty, an open detail, an open menu, a filter panel, an error.
- Look at each capture with the checklist below. Put the captures in a contact sheet (e.g. `magick montage`) to compare screens side by side; inconsistency shows up across screens, not within one.
- When something looks wrong, confirm it in code before calling it a finding: a computed style, the component, the query behind a count. A link at 16 px beside 11 px links was a shared `.text-button` with no font size; that's a finding with a `file:line`, not "links look big".
- Dev overlays (framework badges, error toasts from the dev server) aren't findings. Note them so nobody fixes them.

## The noise checklist

Each item is something to remove or shrink unless it changes what a user decides or does next.

**Copy and headings**
- A page header is a plain title, at most one sentence that helps, and the page's actions. No eyebrow label above it, no decorative punctuation, no tagline under it.
- One headline per screen. A second "hero" headline that explains the feature is marketing copy; cut it.
- No slogans, brand sign-offs, footnotes under composers or "powered by" lines inside the app.
- Section titles say what's in the section ("Recent requests"), not a pitch ("Everything your team needs").
- Labels match everywhere. If the list says "Unassigned" and the detail pane says "No human owner", pick one.

**Chrome**
- Navigation holds navigation. Promo cards, "about this build" links and section labels like WORKSPACE go.
- Check the header, expanded and collapsed sidebar, and mobile drawer with a long email, a missing name and one versus multiple workspaces. The email should fit or truncate without displacing controls. Give an icon-only trigger an accessible account label. Check that Sign out is hidden until the menu opens.
- Open the account menu by keyboard and by touch. Check the full identity, follow Profile settings, save a display name and reopen the menu. Verify the new name immediately and after reload, with the same login email and workspace. Check that dismissing preserves the session and Sign out ends it. In a demo or shared login, don't offer edits to a personal identity that doesn't exist.
- Status pills that never change a decision (an always-on "Local preview") go.
- One count per thing. A count in the header and the same count on the tab is one too many.
- Dev and demo tools ("Load sample data") aren't primary actions once there's data. Move them to the empty state.

**Order and states**
- Dashboards lead with their numbers. The suggested next step is one line with one link, under the numbers, not a hero above them.
- Empty states say what's true and what to do next, and change with the reason (no setup yet, feature off, nothing yet, no match). One generic "Nothing here" is a finding.
- Filters apply on change. An Apply button on a set of selects is a step nobody needs.

**Phones**
- Navigation folds into a slim bar with a menu. The menu still reaches everything the sidebar did, including Profile and the workspace or account switcher.
- A focused detail view hides the page header and anything else above the content.
- Filter panels fold behind a button.

**Primitives**
- Shared components have defaults (size, weight, alignment). A missing default shows up as the same control at three sizes across screens.
- Numbers that get compared use tabular figures.

## Step 3 — Write it up

One document, readable on a phone, with screenshots inline:

- The scope line: screens covered out of total, widths, revision, sample data.
- Findings ordered from quick and safe to larger, each with where it shows (screens and widths), a screenshot, the evidence, and a one-line **Fix**.
- A recommended order, and what you looked at and kept on purpose (eyebrows on sign-in pages, a label that carries meaning), so the next sweep doesn't raise it again.
- Theme status as its own line: does the app ship light and dark with a control? If not, it's a finding from `ux.md` rule 10, not polish.

A sweep is visual review, not an accessibility audit or user research. Say so.

## Step 4 — Fix, then prove it with the same captures

A sweep's fixes are copy, layout and CSS. For that list, "do everything" after the user has seen it is a yes. Anything that touches data, permissions, money or what customers receive still needs its own yes, as in `audit.md`.

- Fix on one branch. Add a shared page-heading component if headers drift; delete the CSS the removed sections used.
- Retake **every** capture from Step 2, at both widths, not just the screens you meant to change. A phone-only rule can change desktop: a toggle's `display: none` lost to a shared `.button` rule later in the cascade and showed on desktop after it shipped. For anything meant to show at one width only, check its computed `display` at both widths.
- Run the repo's lint, type check, build and tests.
- Update the findings document in place: each finding marked fixed, with the after screenshot. Don't append a changelog to it.

## Adding themes during a sweep

If the app is single-theme, adding light and dark is usually the sweep's largest item. What made it go smoothly:

- **Count raw colors first.** `rg -o '#[0-9a-fA-F]{3,8}\b|\bwhite\b'` over the app's CSS gives the size of the job; one app had about 340 color values, 120 distinct.
- **Map them to roles, not to new values.** About 20 tokens cover most apps: surface, subtle and muted surfaces, border and strong border, text, muted and faint text, link, tint and tint border, inverse, and warn, danger and ok for background, border and text. Assign each literal by the property it sits in (background, border, text) and its lightness, with a script. Accept small shifts in the light theme and screenshot it before and after.
- **`light-dark()` plus `color-scheme` gives System with no JavaScript.** Store the choice in a cookie and render it on the server when the layout is already dynamic, so there's no flash and no inline script. If the layout is static, use an inline script before first paint instead.
- **Tokens resolve where they're declared.** In Chrome, a custom property holding `light-dark()` takes the color scheme of the element that declares it, not the one that uses it. A light preview inside a dark page needs the tokens declared again on the preview's class. Previews of a customer's own page or widget stay in the customer's theme.
- **Logos need a variant.** Swap to the brand's light-on-dark logo; never recolor the mark.
- **Check every theme on every screen,** plus the OS scheme emulated as light and dark while the control is on System, and a reload that keeps the choice.
- **Write the rule down.** One line in `.agents/design.md`: style only with the tokens, never raw values, so the next feature doesn't bring hex codes back.
