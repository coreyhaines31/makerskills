# UI quality: the bar, the spec and the proof

`ux.md` makes sure every state exists and help sits where people hesitate. This file sets the bar for how the product *feels*: fast, calm, keyboard-friendly, forgiving. It's drawn from teams whose UI people point to (Linear, Figma, Notion, Stripe, Vercel, Raycast, Apple), and every rule links its source. Depth lives in the design skills routed from `ux.md`. This file says what "good" means and what evidence proves it. `ui-from-source.md` adds the twelve words from Lauren (@poteto) as spec lines and checks, plus rules read from the source of sonner, vaul, cmdk, shadcn/ui, tldraw, Twenty, Midday and Loopo.

## The bar

Each rule is the standard; the bullets are the specifics and where they come from.

1. **Budget latency per action, and measure it.**
   - Feedback within 0.1 s feels like direct manipulation, under 1 s keeps the user's flow, and past 10 s needs a percent-done indicator and a clear way to cancel ([NN/g](https://www.nngroup.com/articles/response-times-3-important-limits/)).
   - Pointer work is stricter: Diego Haz cites CHI 2015 research where delay becomes noticeable around 55 ms when dragging and 96 ms when tapping ([diegohaz](https://x.com/diegohaz/status/2128298193737965651)). Mutations (`POST/PATCH/DELETE`) complete in under 500 ms ([Vercel](https://vercel.com/design/guidelines#network-latency-budgets)).
   - Linear built its sync engine first so the app has no loading screens ([Linear video](https://www.youtube.com/watch?v=icRjQePEa_A), ~15:00). Figma reverted UI3's floating panels once it learned they slowed people down: "Speed is a feature" ([Figma](https://www.figma.com/blog/our-approach-to-designing-ui3/)).

2. **Be optimistic where success is likely, honest where it isn't.**
   - Update the UI immediately, reconcile on the server response, and on failure show an error and roll back or offer Undo ([Vercel](https://vercel.com/design/guidelines#optimistic-updates)).
   - This sits under `ux.md`'s honest-states rule, not over it. Optimistic is for local, reversible, likely-to-succeed changes: rename, reorder, toggle, label, status. Sends, payments, invites and anything with an outside side effect stay *pending* until the server confirms.

3. **Loading states don't flicker and don't lie.**
   - Show something right away, and let people keep working while content loads. Use determinate progress when you know the duration ([Apple HIG: Loading](https://developer.apple.com/design/human-interface-guidelines/loading)).
   - Spinners and skeletons get a ~150–300 ms show-delay and a ~300–500 ms minimum visible time. Skeletons mirror the final layout. Loading buttons keep their label ([Vercel](https://vercel.com/design/guidelines#minimum-loading-state-duration)).
   - Don't render "No results" before the data has arrived; show the loader ([Raycast](https://developers.raycast.com/basics/prepare-an-extension-for-store)). A spinner isn't a state design.

4. **Keyboard-first, and the keyboard is discoverable.**
   - Every flow works from the keyboard and follows the WAI-ARIA patterns ([Vercel](https://vercel.com/design/guidelines#keyboard-works-everywhere)).
   - Products with many objects or actions get a command menu: ⌘K opens it, typing filters, ↵ runs the primary action, ⌘↵ the secondary, Esc goes back one level ([Raycast](https://manual.raycast.com/keyboard-shortcuts)). [cmdk](https://github.com/pacocoursey/cmdk) is the unstyled React component, with empty and loading states built in.
   - Teach shortcuts where the action lives: in the menu item and in the icon's tooltip. Raycast shows them in place when you hold ⌘. Use the platform's symbols and handle non-QWERTY layouts ([Vercel](https://vercel.com/design/guidelines#locale-aware-keyboard-shortcuts)).

5. **The work gets the attention; chrome recedes.**
   - Linear: "Don't compete for attention you haven't earned" (a dimmer sidebar so the content leads) and "Structure should be felt not seen" (fewer, softer separators) ([Linear](https://linear.app/now/behind-the-latest-design-refresh)).
   - Figma stripped UI3 back "until they were missed", then added back what people needed ([Figma](https://www.figma.com/blog/behind-our-redesign-ui3/)). Panels ended up fixed but resizable, and Minimize UI replaced a Hide UI some users found "blunt and limiting" ([Figma](https://www.figma.com/blog/our-approach-to-designing-ui3/)).
   - Pick a density for the audience (a daily-use tool can be dense), then check it holds at empty, sparse, dense and error ([Vercel](https://vercel.com/design/guidelines#all-states-designed)).

6. **Opinionated defaults; the product shapes the habit.**
   - Linear puts due dates in a submenu, allows one assignee per issue, and keeps the project-update box small so updates read like comments ([Linear video](https://www.youtube.com/watch?v=icRjQePEa_A), ~02:00–04:00). Its method: purpose-built, simple first, then powerful ([Linear Method](https://linear.app/method/introduction)).
   - Notion goes the other way with flexible building blocks and pays for it with "blank canvas syndrome", which it counters with AI-proposed setups and placeholder rows. It also dropped a configurable inbox for a fixed structure ([Notion video](https://www.youtube.com/watch?v=b00sgRR_Vc0), ~03:00, ~08:00).
   - **How this skill resolves it:** default to the opinion the brief's job needs. Offer flexibility only where the audience builds its own setup, and then seed the empty canvas.
   - Don't move controls experts rely on without a measured reason. Figma kept x/y above width/height because swapping them "disrupted muscle memory too much" ([Figma](https://www.figma.com/blog/behind-our-redesign-ui3/)), and let people opt out of the UI3 beta while they learned it ([Figma](https://www.figma.com/blog/our-approach-to-designing-ui3/)).

7. **Type, numbers and color are a system.**
   - Tabular numbers wherever figures are compared, e.g. `tabular-nums` or Geist Mono ([Vercel](https://vercel.com/design/guidelines#tabular-numbers-for-comparisons)). Notion uses them so numbered lists line up.
   - Build color in a perceptual space so contrast holds by construction. Stripe's levels guarantee small-text contrast for any two colors five levels apart ([Stripe](https://stripe.com/blog/accessible-color-systems)). Linear generates every theme from three variables (base, accent, contrast) in LCH, which also gives high-contrast themes ([Linear](https://linear.app/now/how-we-redesigned-the-linear-ui)).
   - Text 4.5:1; control edges, focus rings and state fills 3:1 (the `ui-sdk` skill in [vercel-labs/ui](https://github.com/vercel-labs/ui)). Vercel prefers APCA. **This skill** uses WCAG 2 ratios as the pass/fail floor (it's what Stripe targets and audit tools check) and APCA as a design aid.
   - Status never rides on color alone ([Vercel](https://vercel.com/design/guidelines#redundant-status-cues)).

8. **Motion explains where things went, then gets out of the way.**
   - Linear animates a dragged issue into its new status so you see where it landed, and leaves the rest still: animate everything and the UI becomes "like a Christmas tree" ([Linear video](https://www.youtube.com/watch?v=icRjQePEa_A), ~17:00).
   - Animate only for cause and effect. Honor reduced motion, keep it interruptible, animate `transform` and `opacity` (never `transition: all`), and anchor the origin to the trigger ([Vercel](https://vercel.com/design/guidelines#animations)).
   - Rauno Freiberg removed motion from interactions he used hundreds of times a day and felt faster; macOS context menus appear without motion ([Rauno](https://rauno.me/craft/interaction-design)). **Resolution:** high-frequency surfaces (command menu, context menus) get little or no motion. When a menu does animate, it grows from its trigger, as Linear's do.
   - Be consistent. Linear's quality practice started from a recording where one button went dark instantly while its neighbours faded over 150 ms ([Linear](https://linear.app/now/quality-wednesdays)).

9. **Menus, popovers and tooltips forgive the pointer.**
   - Submenus survive a diagonal pointer path. Diego Haz tested four approaches and only a "safe polygon" (pointer to all four corners of the popup, redrawn on every move, ~50 ms settle) passed every path; a 500 ms close delay made menus feel slow ([diegohaz](https://x.com/diegohaz/status/2128298193737965651)). Linear and Notion use safe areas on submenus, and Figma uses one so its AI entry point doesn't vanish on the way to it ([Linear](https://www.youtube.com/watch?v=icRjQePEa_A), [Notion](https://www.youtube.com/watch?v=b00sgRR_Vc0), [Figma](https://www.youtube.com/watch?v=5t8dh3DSdBk) videos).
   - Don't reorder a list while someone is selecting in it. Linear's label picker leaves a toggled item in place until the menu reopens.
   - Delay the first tooltip in a group; its neighbours show instantly ([Vercel](https://vercel.com/design/guidelines#tooltip-timing); Linear does the same). shadcn/ui's `TooltipProvider` defaults to 0 ms, so set it.
   - Hit targets are at least 24 px, 44 px on mobile ([Vercel](https://vercel.com/design/guidelines#match-visual-hit-targets)). Esc closes the innermost layer and focus goes back where it came from ([Vercel](https://vercel.com/design/guidelines#manage-focus)).

10. **Contextual guidance: inline first, tooltips name things.**
    - The sources pull two ways. Linear puts a tooltip on every icon. Vercel says "Prefer inline explanations; use tooltips as a last resort" ([Vercel](https://vercel.com/design/guidelines#inline-help-first)). Figma replaced an icon that "forced users to wait for a tooltip" to see the current blend mode with an inline control, and made visible labels match the aria-labels ([Figma](https://www.figma.com/blog/our-approach-to-designing-ui3/)).
    - **Resolution:** every icon-only control gets a tooltip with its name and shortcut, and a matching accessible name. Explanations, current state, errors, requirements and consequences stay inline as helper text and status cues ("Saved", "Synced 2 min ago", "Only admins can change this").
    - Put status next to what it describes, and say why an action can't run ([Apple HIG: Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)). Errors say how to get out ([Vercel](https://vercel.com/design/guidelines#error-messages-guide-the-exit)).
    - Open-ended AI features show clickable examples, not a blank prompt. Notion narrowed a prompt sandbox to Auto Label with suggestions because people couldn't tell what it could do ([Notion video](https://www.youtube.com/watch?v=b00sgRR_Vc0), ~20:00).
    - Everything in `ux.md`'s contextual-help section still applies.

11. **Accessibility is part of the bar, not a later pass.**
    - Visible and managed focus, a label on every control, semantics before ARIA, zoom never disabled ([Vercel](https://vercel.com/design/guidelines)). Contrast and reduced motion are above.
    - Figma dropped a minimal labeling approach once it learned it would hurt accessibility: "This was a deal breaker" ([Figma](https://www.figma.com/blog/our-approach-to-designing-ui3/)).
    - An automated score is a floor, not a certificate.

12. **Quality is a weekly habit.**
    - Linear's Quality Wednesdays: each engineer fixes one small papercut a week (most take 30 minutes or less, none should take more than about an hour), shows it at the Wednesday meeting, and tracks it with a `quality` label. That's over 1,000 fixes in two years ([Linear](https://linear.app/now/quality-wednesdays)).
    - Do it as a group: it's hard to see the flaws in a UI you built yourself. Mix feature and quality work in every cycle ([Linear Method](https://linear.app/method/introduction)).

## Spec mode: the UI bar

The design record from Step 2 gets a **UI bar** section. Start with Felix Lee's loop ([felixleezd](https://x.com/felixleezd/status/2126009136550949009)):

- **Question the requirement first.** Look at the data before designing the flow. In his example, 94.6% of users never opened the booking sheet but 70% of those who did finished, so the fix was the entry point, not the flow.
- **Options open with what they delete.** Each option starts with a "Deletes:" line (the screens, steps or settings it removes). Exactly one is marked recommended. A person approves before engineering starts.
- **Read out after ship.** Re-read the same metric about two weeks after launch and record what changed.
- For a novel interaction, build two or more directions in code with real data rather than judging static mocks. Linear built five directions for code review; Notion designs much of its UI in code because artboards hide states ([Linear video](https://www.youtube.com/watch?v=icRjQePEa_A), ~27:00; [Notion video](https://www.youtube.com/watch?v=b00sgRR_Vc0), ~14:00).

Then state:

| Item | What to write down |
|---|---|
| Latency budget | Per primary action: feedback target (≤100 ms for direct manipulation), completion target (mutations <500 ms), and whether it's **optimistic** or **pending** |
| Keyboard map | Shortcuts for the top actions, command menu scope (which objects and actions it reaches), focus order, what Esc does at each layer |
| State table | Per screen, from `ux.md`, plus sparse and dense, the loading timing (show-delay, minimum duration, >10 s progress and cancel), and a degraded state for each part that depends on another service (what hides, what keeps working) |
| Density target | Who uses it daily, compact or comfortable, and what recedes |
| Motion inventory | Each animation: what it explains, duration, origin, reduced-motion variant. Anything not on the list doesn't animate |
| Contextual help placements | Control → inline helper text, tooltip (name + shortcut), status cue, or none, and why |
| Color and type | Token source, contrast targets in every theme, where tabular numbers apply |
| Themes | Light and dark both ship, with a Light / Dark / System control (default System, saved, no flash on first paint), for the app and its marketing site. Single-theme only with the owner's opt-out and reason recorded here |
| Component and behavior source | shadcn/ui, UI SDK, cmdk or custom, per component, with version and any beta risk |

## Check and audit: UI checks with evidence

Statuses follow `readiness.md` (pass / gap / not assessed / justified N/A). **Reading code never passes an interaction check. A recorded or scripted run at a stated revision does.** Every pass states its count (journeys run, pages scanned, files linted). A check that ran on nothing is *not assessed*: axe "0 violations" on 0 pages isn't a pass. For agent-built features, run Rasmic's verifier loop: preview link → an agent exercises the feature while recording → pass or fail → loop until it passes → PR and human review ([Rasmic](https://x.com/Rasmic/status/2128351848272728276)). The recording is the evidence.

| Check | Passes with | Gap when |
|---|---|---|
| Keyboard-only journeys | A recorded or scripted (Playwright) keyboard-only run of each critical journey, focus visible at every step | A step needs a pointer, focus is lost, trapped or hidden under a sticky element |
| Input → feedback latency | A performance trace with CPU throttling (e.g. 4×): input event to next paint for each primary action, plus mutation round trip, compared with the budget | A primary action misses its budget (state the numbers) |
| Optimistic rollback | A forced failure (offline or mocked 500) shows an error and rolls back the record and every list, board or count it touched, or offers Undo | Silent loss, a silent rollback, or the UI keeps showing success |
| Loading states | A throttled-network recording: no flicker on fast responses, skeletons without layout shift, >10 s shows progress and cancel | Blank screen, flicker, "No results" before data, a spinner with no end |
| Accessibility | axe or Lighthouse on key screens with the score, tool version and revision, plus one screen-reader pass of the key journey. Generated or design-exported code gets the same check; looking exact isn't evidence | Any serious violation on an essential journey (needs an explicit decision, per `standards.md`) |
| Contrast and color tokens | Token check of every surface/text pair in every theme: text 4.5:1, control edges and focus 3:1 against each surface they sit on, status fill and text tones both. A token-only lint over the UI code: N files scanned, 0 raw hex/`rgb()`/`hsl()`, palette classes or raw radii outside the theme | Any pair below target, a raw value outside the theme, or a library default taken on trust |
| Theme control | A scripted run in both themes of the key screens and the marketing pages (screenshots), with the OS scheme emulated as light and then dark, the control switching each theme and surviving a reload, and a throttled first load with no wrong-theme flash. Contrast runs per theme | **Blocking gap** when the app or marketing site ships one theme and the spec has no recorded owner opt-out (dark-only passing contrast doesn't change that). Also a gap: no visible control, System isn't the default, the choice doesn't persist, or the wrong theme flashes first. "Justified N/A" never covers a missing theme without the opt-out |
| Worst-case data | **break-ui** or a fixture with long strings, zero, one, thousands, RTL and other locales; screenshots | Overflow, clipped text with no way to read it, broken plurals or layout |
| Reduced motion | A run with `prefers-reduced-motion` emulated | Motion still plays, or motion was the only cue |
| Responsive | Screenshots of every screen at mobile, laptop and ultra-wide (zoom to 50%) ([Vercel](https://vercel.com/design/guidelines#responsive-coverage)), retaken at every width after any responsive change. Anything meant for one width has its computed `display` checked at the others | Layout breaks, content is unreachable, or a control meant for one width shows at another |
| Menus and tooltips | A scripted diagonal pointer path into a submenu; tooltip group timing; Esc and focus return | The submenu closes en route, a list reorders mid-selection, focus is lost |
| Contextual help | Accessibility-tree dump plus screenshots: every icon-only control named, tooltip shows name and shortcut | An error, requirement or consequence lives only in a tooltip, or an icon has no name |
| Agent bridge (UI SDK) | The `createAgent` snapshot test passes in CI: every entry named, `act` reaches the named controls, `data-agent-confirm` steps refused without approval | Unnamed entries, or a consequential action runs without a person |

In **audit**, these feed the UX lens. "Feels slow" or "feels cluttered" is a question until there's a number or a recording. Note whether the team has a quality ritual; its absence is a finding, never a readiness gap.

## Stack guidance (Next.js + TypeScript + Tailwind + shadcn/ui + Prisma)

- **shadcn/ui stays the default component layer.** Most apps never need more.
- **UI SDK by Vercel** ([vercel-labs/ui](https://github.com/vercel-labs/ui), [docs](https://ui-sdk.dev/docs)) is a library of behaviors (focus, roving focus, selection, typeahead, popups, dismissal, drag and drop, and the ARIA they need) in `@ui-sdk/core`, with adapters for React, Vue, Svelte, Solid, Web Components and Angular, and a starter set of more than 50 unstyled components. It's in beta (0.1.0-beta.1, Apache 2.0), and the React adapter needs React 19 or later ([InfoQ, Nov 2026](https://www.infoq.com/news/2026/11/vercel-ui-sdk/)). Reach for it in two cases:
  - The app needs interactive components shadcn/ui doesn't ship: a tree, token input, reorderable lists or cards between columns, transfer lists, complex comboboxes, a waterfall. @ctnicholasdev's interior-design demo for Liveblocks, with several kinds of drag and drop plus multiplayer, is the kind of app it suits ([post](https://x.com/ctnicholasdev/status/2127803504937078953)).
  - The product should be operable by an agent inside the browser (next bullet).
- **Adopting UI SDK.** Install `@ui-sdk/react` and `@ui-sdk/core` plus its agent skill (`npx skills@latest add vercel-labs/ui --skill ui-sdk`), and import `@ui-sdk/core/layer.css` above Tailwind. Record the beta risk in the brief: the pinned version, its own tests (`checkPattern` from `@ui-sdk/core/testing`), and what you'd fall back to. Don't run two libraries for the same component.
- **The agent bridge is an O5 surface.** `createAgent` gives an in-browser agent `snapshot`, `act` and `query` over named components, and change callbacks see `source: "agent"` and can cancel. Mark consequential actions with `data-agent-confirm` and route its `allow` to a person; mark fields an agent may fill but never read with `data-agent-secret`, and regions it shouldn't see with `data-agent-hidden` ([agent-ready reference](https://github.com/vercel-labs/ui)). The policy is the UI's: the server still authorizes every action, and `trust.md` decides which actions count as consequential. It doesn't replace an API, CLI or MCP for headless jobs; pick the surface by the job, as in `trust.md`.
- **Chat and agent UIs:** AI Elements, components built on shadcn/ui for the AI SDK (message threads, inputs, reasoning panels, response actions), installed with `npx ai-elements@latest` ([Vercel](https://vercel.com/changelog/introducing-ai-elements)).
- **Command menu:** [cmdk](https://github.com/pacocoursey/cmdk). Its README notes good performance up to 2,000–3,000 items, so search server-side beyond that.
- **Review pass:** Vercel's [Web Interface Guidelines](https://vercel.com/design/guidelines) through the **web-design-guidelines** skill, and an `AGENTS.md` line pointing agents at the guidelines during generation, as Vercel suggests.

## Sources

- NN/g, Response Times: The 3 Important Limits: https://www.nngroup.com/articles/response-times-3-important-limits/
- Diego Haz on hover menus and the CHI 2015 latency numbers: https://x.com/diegohaz/status/2128298193737965651
- Linear: Behind The Scenes Of Linear's Design (video): https://www.youtube.com/watch?v=icRjQePEa_A
- Linear: A calmer interface for a product in motion: https://linear.app/now/behind-the-latest-design-refresh
- Linear: How we redesigned the Linear UI (part II): https://linear.app/now/how-we-redesigned-the-linear-ui
- Linear: Quality Wednesdays: https://linear.app/now/quality-wednesdays
- Linear Method: https://linear.app/method/introduction
- Figma: Our approach to designing UI3: https://www.figma.com/blog/our-approach-to-designing-ui3/
- Figma: Behind our redesign, UI3: https://www.figma.com/blog/behind-our-redesign-ui3/
- Figma team interview (video): https://www.youtube.com/watch?v=5t8dh3DSdBk
- Notion team interview (video): https://www.youtube.com/watch?v=b00sgRR_Vc0
- Stripe: Designing accessible color systems: https://stripe.com/blog/accessible-color-systems
- Vercel Web Interface Guidelines: https://vercel.com/design/guidelines
- Raycast keyboard shortcuts: https://manual.raycast.com/keyboard-shortcuts
- Raycast: Prepare an extension for the Store: https://developers.raycast.com/basics/prepare-an-extension-for-store
- Apple HIG, Loading: https://developer.apple.com/design/human-interface-guidelines/loading
- Apple HIG, Feedback: https://developer.apple.com/design/human-interface-guidelines/feedback
- Rauno Freiberg, Invisible Details of Interaction Design: https://rauno.me/craft/interaction-design
- cmdk: https://github.com/pacocoursey/cmdk
- UI SDK: https://github.com/vercel-labs/ui and https://ui-sdk.dev/docs
- InfoQ, Vercel Releases UI SDK: https://www.infoq.com/news/2026/11/vercel-ui-sdk/
- Vercel, Introducing AI Elements: https://vercel.com/changelog/introducing-ai-elements
- Felix Lee's design loop: https://x.com/felixleezd/status/2126009136550949009
- Rasmic's verifier loop: https://x.com/Rasmic/status/2128351848272728276
- @ctnicholasdev (Liveblocks), UI SDK demo: https://x.com/ctnicholasdev/status/2127803504937078953
