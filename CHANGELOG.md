# Changelog

All notable changes to `makerskills` are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

**Versioning note**: the plugin tag (e.g. `v0.5.0`) reflects the meta-collection version. Each skill has its own `metadata.version` in its SKILL.md frontmatter that evolves independently — a plugin release may contain skills at different internal versions.

---

## [v1.22.1] — 2026-12-17

### Changed
- **`radar` v0.5.0:** Try existing Grok native X tools or the signed-in CLI before paid account polling. Documents keyword, semantic, account and thread search, bounded headless commands, metadata checks, plan quotas and fallback behavior. Adds an optional `x` keyword engine and updates doctor and scheduling guidance. The CLI recipe is source-checked; live verification requires an installed, authenticated CLI (#128).

## [v1.22.0] — 2026-12-12

### Added
- **`product-manager` v0.12.0: sweep mode.** New `references/ui-sweep.md` turns a UI cleanup into a repeatable run: inventory every route, screenshot each screen at 1440 and 375 px before reading code, confirm anything odd in code, write findings ordered from quick to larger with a fix each, then fix on a branch and retake every capture. A noise checklist covers what to cut from app screens (eyebrows, second headlines, slogans, promo cards in navigation, duplicate counts, dev tools as primary actions, Apply buttons on filters) and what phones need (a slim menu bar that still reaches sign-out and the account switcher). App screens default to quiet. A theme section covers adding light and dark to a single-theme app: count raw colors, map them to about 20 role tokens by property and lightness, `light-dark()` with a server-read cookie for no flash, and redeclaring tokens on light previews because Chrome resolves them where they're declared. The responsive check now retakes every screen at every width after a responsive change and checks the computed `display` of width-specific controls, after a phone-only toggle shipped visible on desktop. Learned from a sweep of UserValet's operator app.

## [v1.21.0] — 2026-12-05

### Added
- **`product-manager` v0.10.0: UI quality bar, plus rules read from source.** New `references/ui-quality.md` sets a sourced bar for how an app feels, from Linear, Figma, Notion, Stripe, Vercel, Raycast and Apple: latency budgets per action (NN/g limits, Vercel's 500 ms mutations), optimistic updates that roll back while sends and payments stay pending, loading states that don't flicker, keyboard-first with a command menu, chrome that recedes, opinionated defaults, perceptual color with WCAG contrast floors, motion that explains where things went, safe-polygon submenus, and inline-first contextual help where icon-only controls get a tooltip with name and shortcut. Linear's Quality Wednesdays is the habit. Spec records a UI bar (latency budget, keyboard map, motion inventory, help placements, component source) using Felix Lee's loop; check and audit get UI checks that pass only on a recorded or scripted run. Stack guidance keeps shadcn/ui as the default and says when to reach for Vercel's UI SDK (beta, React 19+): components shadcn/ui doesn't ship, or a UI an in-browser agent operates through `createAgent` with `data-agent-confirm` on consequential actions. `ux.md` routes to `ui-sdk`, `break-ui` and `apple-design`. Adds "make it feel like Linear" as a trigger. New `references/ui-from-source.md` applies the twelve words from Lauren (@poteto) (coyote time to vacuously true) as spec lines and checks, and adds rules read from sonner, vaul, cmdk, shadcn/ui, tldraw, Twenty, Midday and Loopo (Ingot UI), each linked to the lines read at a pinned commit with license notes: dismiss and drag thresholds, shortcuts scoped to the top layer and quiet while typing, toasts that pause and announce, empty states that say why, filters in the URL, per-part error boundaries, status fill vs text tones, dark mode designed with numbered contrast rounds, and "dead buttons are not fine". Eleven new checks (dead controls, waits that end, confirmed writes agree, failure isolation and more). In `ui-quality.md` a pass now needs a non-zero count, contrast covers every token pair plus a token-only lint, and a silent rollback is a gap. Light and dark is now required: web apps and their marketing sites ship both themes with a Light / Dark / System control (default System, saved, no flash), and check/audit mode treats a single-theme app without a recorded owner opt-out as a blocking gap.
- **`dispute-evidence` v0.1.0:** Instrument any app so chargebacks and refund fights have real rows — sign-in logs, content views/downloads, checkout ToS consent + policy versioning, mail message ids, dispute webhook alerts, admin evidence export, and log-retention guidance. Hard rules: never auto-submit evidence to Stripe, never silently change refund windows, evidence writes are best-effort. Worked example from Swipe Files ([conversionfactory/swipefiles-nextjs#97](https://github.com/conversionfactory/swipefiles-nextjs/pull/97)). Checklist + worked-example references.

### Changed
- **`product-manager` v0.11.0: agent surfaces match the UI.** Follows v0.10.0 (UI quality bar). Whether to ship an API, MCP, CLI or SDK is still an applicability call, leaning yes for SaaS. Once any ships, every UI action is reachable through it, through the same policy, unless the spec records an exception with a reason. Actions that need a human get an approval flow instead of a gap. Spec mode writes a capability matrix and names one source of truth. Check and audit count UI actions per surface (zero examined is *not assessed*), treat unmapped actions as blocking, and run a 3–5 task agent smoke test through MCP alone.

## [v1.20.0] — 2026-11-18

### Added
- **`product-manager` v0.8.0: agent feedback tool.** Every MCP server or agent-facing CLI ships a `submit_feedback` tool, so agents report missing, broken or confusing tools to the builder with typed fields (task, kind, impact, what was tried). Tool responses point at it only on unexpected failures or empty searches. Reports are scrubbed, routed to triage, and treated as untrusted input. Part of the O5 standard and the readiness check. Pattern from Sentry MCP's `submit_feedback_to_sentry_team` (getsentry/toolkit), via Matt Ambrogi and David Cramer.

## [v1.19.3] — 2026-11-17

### Changed
- **`product-manager` v0.7.3: theme choice.** If an app or its marketing site ships light and dark, users get a visible Light / Dark / System control, defaulting to System, saved, and applied before first paint. Readiness checks now exercise switching and reloading.

## [v1.19.2] — 2026-11-17

### Changed
- **`product-manager` v0.7.2: picking typefaces.** Design routing names FaceTypes (Tony McGuigan), a curated library of free and open-source fonts, for shortlisting type when the brand has none. Confirm the licence at the font's official source, download from there, and record it in the design record.

### Fixed
- **`skillify` v0.3.2: current skill-authoring companion.** The old `compound-engineering:create-agent-skill`, `compound-engineering:skill-creator`, and `compound-engineering:heal-skill` names no longer exist upstream. skillify now points at one companion instead of three: Anthropic's [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator), which creates new skills, improves existing ones, and runs QA. It stays optional. The README compose table says the same.
- **`toolify` v0.1.3:** drops `compound-engineering:context7` from Composes with, since compound-engineering no longer ships it (the bundled Context7 MCP was removed too). Step 2 still prefers context7 if your agent has it.
- **`decide` v0.5.1** and **`second-brain` v0.2.2:** revisit reminders and scheduled vault maintenance point at `loopify` instead of the retired `compound-engineering:schedule`.

## [v1.19.1] — 2026-11-11

### Changed
- **`product-manager` v0.7.1: theme tooling.** Design routing names Graphical (Josh Puckett) for building a shadcn theme between direction and screens, and the skill reads its `GUI.md` like `.agents/design.md` (#111).

## [v1.19.0] — 2026-11-10

### Added
- **`product-manager` v0.7.0: defensibility.** New `references/defensibility.md`: the AI attacks on an app (customers building the three features they use, parity in months, platforms shipping your feature, shrinking seats), the moats that stopped working, and the 8 that still hold, each with a test question and the product decisions that build it. The brief records which moat v1 builds toward, and audits score each moat 0–10 with evidence. Adapted from Rob Walling's "The Only SaaS Moats Left in 2026" and Idea Browser's Fable 5.2 moats post (#108).

### Changed
- **`business-brainstorm` v0.5.0:** the Moat step checks the same 8 moats and the demand-side attacks (#108).

## [v1.18.0] — 2026-11-10

### Changed
- **`product-manager` v0.6.0: agent surfaces.** Agent access (O5) now picks the surface by the job: MCP so agents discover the app, a CLI for bulk data an agent can grep. Start with one surface. If you ship both, use one login, put steering in tool descriptions and responses, and build only on the parts of MCP harnesses widely support. Green Room is the worked example. The audit model lens adds a "harness drift" question. Adapted from David Cramer's "MCP or CLI? Yes." (#105).

## [v1.17.0] — 2026-11-09

### Fixed
- **`social-fetch` v0.1.4: LinkedIn via Apify.** The `apify/linkedin-*` actors return 404, so the fallback now uses `johnvc/linkedin-posts-api` and `johnvc/linkedin-profile-api`. Apify examples send the token in an `Authorization` header instead of the URL (#60, thanks @johnisanerd).
- **`watch-video` v0.3.1: pipeline fixes.** Changes:
  - yt-dlp metadata comes back as one JSON object.
  - English-only subtitle tracks avoid HTTP 429.
  - `--merge-output-format mp4` and `-fps_mode` replace older flags.
  - Lossless Python caption cleanup.
  - faster-whisper is pinned to a compatible PyAV.
  - A rule against `$` before a digit, which agent hosts replace with command arguments.
  - The Whisper snippets now also write timestamped SRT for the loop check (#40, thanks @Albert-4096).

## [v1.16.0] — 2026-11-09

### Added
- **`product-manager` v0.5.0: security routing.** Security work now routes to Brie Russell's [cybersecurity-skills](https://github.com/briiirussell/cybersecurity-skills) (MIT) when installed. The routing covers threat-modeling, owasp-audit, api-audit, secrets-audit, dependency-audit, iam-audit, prompt-injection, business-logic-testing, privacy-engineering, mobile-audit, cicd-security and agent-supply-chain-audit. Active testing still needs an authorized target, a sandbox and a yes.

## [v1.15.0] — 2026-11-09

### Added
- **`castmate` v0.2.0: `grok` castmate.** Grok 4.7 through OpenCode's xAI provider (needs `XAI_API_KEY`). Setup steps are in `references/cli-setup.md`. Any newer Grok works with `-c opencode:xai/<model-id>`.
- **`watch-video` v0.3.0: Whisper loop check.** Before using a Whisper transcript, it scans for runs of identical captions. One real run replaced 95 of 105 minutes of a call with "Yep." while exiting 0. If it finds a loop, it re-transcribes with conditioning off (flags given for MLX, faster-whisper, and whisper.cpp).
- **`watch-video` v0.3.0: dense second pass.** For bug reviews and working sessions, it re-extracts ±20s windows around each bug or change at 1 frame/3s. This catches flash-frame UI states and exact repro steps that the normal cadence misses.

### Fixed
- **`castmate`: OpenCode 2.x.** Every OpenCode call failed on the removed `--pure` flag. Read-only runs also ignored the old permission setting and could write files. They now use OpenCode's `plan` agent, which blocked writes and shell commands in testing. The old setting is still passed, so builds that honor it keep blocking `.env` reads.
- **`social-fetch` v0.1.3: ScrapeCreators key.** When `SCRAPECREATORS_API_KEY` looks unset, it retries through the shell profile before giving up, since agent shells often skip it. It also notes fxtwitter as a free first try.

## [v1.14.0] — 2026-11-09

### Added
- **`product-manager` v0.4.0: audit mode.** Point an agent at a repo and ask "do a comprehensive audit and tell me how we could improve the app", for example on the day a new model ships. It runs seven lenses: product fit, UX, trust, performance, proof, an agent-ready codebase, and a **model lens**.
  - **Model lens:** inventories every model call, gets current model facts from `claude-api` or the provider's docs, and asks what the new model makes obsolete, newly possible, removable or stale (including thresholds tuned to one model).
  - **Findings:** ranked by impact, confidence and effort, each with evidence.
  - **Memory between runs:** audits save to `docs/product/audits/<date>-<model>.md`, so the next run leads with what's fixed, still open, new, changed because of the model, and missed last time.
  - **Guardrails:** never swaps a production model mid-audit. Evals need a yes naming the models, sample size, inputs and cost, with rules for customer data and judging.
  - Read-only, with no launch verdict. Picked findings can go to `/improve plan`. Tested with 3 simulated scenarios.

### Fixed
- `product-manager` writes its output to `docs/product/` as documented. A rename had produced `docs/product-manager/`.

## [v1.13.0] — 2026-11-09

### Added
- **`product-manager` v0.3.0:** routes to [shadcn/improve](https://github.com/shadcn/improve) when it's installed. Accepted build units and blocking readiness gaps become self-contained plans that cheaper models can execute. `/improve branch` runs before each PR.

## [v1.12.0] — 2026-11-09

### Changed — breaking
- **`pm` is now `project-manager`** (v0.2.0). This separates it from `product-manager`. Use `/project-manager`. Saying "pm" or "/pm setup" etc. still routes to it through its trigger phrases. Board configs move from `~/.config/makerskills/pm/` to `~/.config/makerskills/project-manager/`. If only the old directory exists, the skill reads it and offers to move it. Sibling skills and docs now point at `project-manager`.

### Added
- **New skill: `product-manager`** (v0.1.0). Plan, build, or check an app from brief through launch readiness. There are three modes: spec, check and fleet. The workflow:
  - Brief with the better-model test.
  - Default stack: Next.js + TypeScript + Prisma ORM + Prisma Postgres + Better Auth, or Swift for Apple platforms.
  - UX state tables with a contextual-help contract.
  - Five outcomes (roles, feedback, security, analytics, agent access), each checked for applicability.
  - Measure-first performance with a cache contract.
  - A readiness report using pass / gap / not assessed / justified N/A.

  Stops at launch-ready; marketing and growth go to `launch`.
- **`product-manager` v0.2.0: design routing.** Step 2 now reads `.agents/brand.md` and `.agents/design.md` first. It then routes to Zach Stevens' design skills ([zstvns/design-skills](https://github.com/zstvns/design-skills)), impeccable, hallmark, Emil Kowalski's skills, frontend-design, web-design-guidelines and swiftui-pro, plus motion, 3D and game-dev skills. All are linked, not copied, and used only if installed.

---

## [v1.11.0] — 2026-11-04

### Added
- **New skill: `ci-audit`** (v0.1.0). Find and fix wasted GitHub Actions time across one repo or a whole portfolio. A stdlib Python script (`scripts/ci_audit.py`) does the measuring:
  - `inventory`: which repos run Actions, private vs public.
  - `month`: billable minutes by workflow, with per-job minute rounding and the macOS 10× multiplier.
  - `jobs`: queue, setup and run time per job, failures, and runner labels.
  - `steps`: per-step seconds for one run.
  - `schedules`: every cron on the default branch as runs per month.

  The SKILL.md checks for silently broken scheduled pipelines before timing anything, ranks fixes by minutes saved, and ships them as small PRs with warm-cache before/after numbers. `references/fixes.md` is the playbook, including what measured slower and why. `references/gotchas.md` covers billing, measurement and tooling traps. Built from a two-day audit of about 20 repos.

---

## [v1.10.1] — 2026-11-03

### Added
- **`castmate` setup guide** (#67). New `references/cli-setup.md` covers install, login, a test command, the read-only level, and gotchas for each CLI:
  - **Gemini CLI:** personal Google sign-in ended in 2026-06, so it needs an API key. The guide covers recovering after a failed Google sign-in, and rotating a key that's also saved in the keychain.
  - **Antigravity:** its installer edits shell profiles (with a PATH fix for Linux bash), sign-in can work without a browser, and `agy models` lists what your account can use.

  It also explains how to find the script outside an agent. Two simulated new users (codex-sol-high and gemini-argon) walked through it before release, and their stumbling points are fixed.

### Changed
- **`castmate` first-run UX** (#67):
  - Failed runs and `test` now print a `hint:` with the fix and the matching guide section, covering Gemini's ended sign-in, expired logins, unavailable models, and Antigravity's denied-tool empties.
  - `test` shows the last stderr lines instead of Codex's startup banner.
  - SKILL.md tests castmates before the first cast, never asks for API keys in chat, and no longer claims "no API keys."
  - INSTALL no longer implies Codex is required.

## [v1.10.0] — 2026-11-03

### Added
- **New skill: `castmate`** (v0.1.0, #61). Pull in the right model for the right job. Delegate mode hands one agent CLI a task, read-only or with `--write` ("have codex write the migration"). Fan-out mode sends one prompt to several CLIs for independent read-only reviews, and the host synthesizes agreements, disagreements, risks, and blind spots. Rounds mode repeats the fan-out, and castmates confirm, refine, or invalidate earlier findings. A stdlib Python script (`scripts/castmate.py`) handles the mechanics:
  - prompts go over stdin;
  - each castmate runs in its own process group, so timeouts and Ctrl+C also stop the processes it started;
  - a timeout keeps the partial output;
  - a heartbeat prints every 30 seconds;
  - each run writes a `run.json` manifest.

  Adapters are data, not code. Claude, Codex, Gemini CLI (API key; read-only enforced by an admin-tier policy, because plan mode alone let writes through), and Antigravity are verified; Amp, OpenCode, Cursor, and Kiro are ported but unverified. Personal aliases, groups, and adapters go in `$MAKERSKILLS_CONFIG/castmate/config.json`, and any model ID passes straight through (`-c codex:gpt-5.7@high`), so a new model release needs no update. The casting guide defers to the user's own dated `casting.local.md`. Six review presets are included: bughunt, security, regression, contracts, invariants, hotspots. Adapted from [counselors](https://github.com/aarondfrancis/counselors) by Aaron Francis (MIT). That repo is unmaintained, and this port fixes its open bugs: orphaned child processes, timeouts that wrote no output, base-URL env vars being dropped, and duplicate tool output colliding. 22 → 23 skills.
- **`castmate` hardening** (#63), from a castmate self-review (codex-sol-high + gemini-argon), with each finding reproduced before fixing:
  - **Claude:** read-only no longer runs repo hooks. A planted `SessionStart` hook ran under the old flags; it's blocked by `--safe-mode --setting-sources user`.
  - **Codex:** read-only no longer loads user MCP servers or ChatGPT app connectors (`--ignore-user-config`). Live web search moves to a `codex-research` alias.
  - **Gemini:** read-only blocks MCP tools and the plan-mode escape.
  - **Downgraded to `best-effort`:** Antigravity, Amp, OpenCode, Cursor, and Kiro, until each one blocks repo and MCP config.
  - **SIGTERM** now stops castmates like Ctrl+C does. Queued castmates never start after an abort, and interrupted runs exit 128+signal.
  - **Smaller script fixes:**
    - output labels stay unique;
    - `config.json` overrides of `readOnly`/`write` merge key by key;
    - `test` runs in an empty folder and needs a bare `OK`;
    - `--out` must be new or empty, and outside the tree a read-only run reviews;
    - more code-injection env vars are stripped.
  - **SKILL.md** now says what `enforced` covers, and that only Codex limits writes to `--cwd`.
- **ARCHITECTURE: skills that ship scripts.** Standard library only, no state stored next to the script, shipped defaults kept read-only in `references/`.

### Changed
- **`maker-council` v0.3.0** (#57). Council sessions run in rounds instead of one pass. Members write opening cards blind (parallel subagents where the host has them), then rebut, concede, and say whether they moved, then vote on the chair's draft. The brief always includes the user's lean, "don't do it," and a smaller option, with guesses marked `(assumed)`. If the openings all agree, the chair assigns members to argue the strongest unbacked option. Cards score every option and rate each one's reversibility and ruin risk; the verdict reports option scores and spread, and caps a recommendation that a member flags as ruinous or that most members call irreversible (the cheapest reversible test becomes a precondition, and members vote on it). The chair confirms swing assumptions before Round 1 and keeps the chat verdict under 200 words; every round is saved in a session folder. Round costs are stated (roughly 0.7–1.4M tokens for a four- or five-seat council in testing). Adapted from Nate Herk's Roast Room ([nateherkai/roast-room](https://github.com/nateherkai/roast-room), MIT).

## [v1.9.0] — 2026-10-22

### Added
- **`skillify` v0.3.1 — TEST mode** (#41). Role-plays 3–6 quarantined scenarios through a skill (canonical, terse, boundary, refusal, lazy answerer, die-and-resume, missing config), judges each transcript against a fixed rubric (applied vs. recited, specific vs. generic, held the bar, refusal fired, tone vs. substance, pacing, artifacts, self-contained), and returns a verdict table plus patch list for UPDATE mode. New `references/test-rubric.md`. Adapted from Jason Cohen's `exercise-asb-skill` ([asmartbear/asb-skills](https://github.com/asmartbear/asb-skills), CC BY 4.0). v0.3.1 (#49): TEST is always a dry run (no writes, drafts, issues, pushes, or paid calls), and the version under test is pinned with a git worktree.
- **`maker-council` v0.2.0 — Jason Cohen joins the bench** (#45). The pricing, positioning, and specificity lens, grounded in his A Smart Bear essays and *Hidden Multipliers*. A requested off-bench founder no longer gets a seat improvised from memory. 8 → 9 members.

### Changed
- **`decide` v0.5.0** (#42, #48). A Step 0 screen for already-decided input (retroactive log), validation-seeking, and no-options input. A hold-the-bar rule: two pushes with candidate answers, then tag `(unanswered)`. Weak inputs route to Wait or Decide smaller, and a test must have a pass/fail bar. A real-decision check (rejected alternative + accepted downside). The archive gains Rejected alternative / Accepted downside / Revised from / Weak spots, and INDEX lines flag `(N weak spots)`. The archive is now a working file created early with an in-progress marker carrying the remaining plan, so a dead session resumes where it stopped.
- **`business-brainstorm` v0.4.0** (#42, #48). Hopes score ❓/❌, never 🟡, and are quoted. The Opposite Test applies to differentiation claims, threats must be present tense, and it refuses validation-seeking or already-committed ideas. The working file and resume work the same way as in decide. The quality notes now use the Build/Sleep/Pass verdict names.
- **Descriptions** (#46). Seven skills that share triggers with a sibling now say which sibling takes the other case: second-brain ↔ company-brain, personal-cfo → company-cfo, deep-research → radar/social-fetch/watch-video, social-fetch ↔ watch-video, skillify → toolify/loopify.

All of the above were tested with `/skillify test` before merging (baseline and after-patch runs are in each PR).

## [v1.8.0] — 2026-10-08

### Added
- **New skill: `radar`** (v0.4.0, closes #29) — standing surveillance on sources you already trust (YouTube, RSS/newsletters, subreddits, Hacker News, Bluesky, Mastodon, X, LinkedIn, keyword searches). Each run fetches only what's new (per-source state files), scores items 1–5 against your stated focus from metadata alone, writes one digest to `<vault>/outputs/radar/`, and auto-captures only score-5 items into `raw/`; everything else waits for `/radar promote`. Failing sources degrade instead of failing the run. Daily scheduling via launchd (macOS) or a systemd user timer (Linux), with the silent-failure list for unattended headless runs. Fetched content is treated as data, never instructions. 21 → 22 skills.

### Changed
- **`company-brain` v0.4.0** (closes #4) — new vaults **start narrow**: seed one revenue-adjacent pilot workflow's dirs (Sales / Content / Ops / Reporting) instead of all eight; capture creates the rest on demand. New `references/rollout.md`: pilot → prove value (queries answered, review cadence, trust) → expand one workflow at a time.
- **`paste` v0.2.0** — clipboard writes go through a temp file, get read back and compared, and the chat preview is built from the read-back, so a hard-wrapped heredoc copy can't ship looking clean. Works on macOS, Linux, and Windows; the temp file is deleted after. Supersedes #21.
- **`social-fetch` v0.1.2** — strategy ladder updates shared with radar.
- **CI** (closes #2) — the portability check now requires a `name` that matches the skill's directory.

## [v1.7.0] — 2026-10-08

### Changed
- **Agent-agnostic skills** (closes #32). The skills now run in Codex, Cursor, and other Agent Skills hosts, and on Linux, not just Claude Code on a Mac.
  - **Memory**: the agent's own memory, else `${MAKERSKILLS_MEMORY:-${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/memory}/`, replacing `~/.claude/memory/` (company-cfo, jab-hook, deep-research, paste, skillify).
  - **Schema docs**: `CLAUDE.md` **or** `AGENTS.md` (second-brain, company-brain, company-cfo). New vaults and CFO roots seed `AGENTS.md` with a `CLAUDE.md` symlink. company-brain no longer hardcodes the `~/code/makerskills` clone path.
  - **Tool names → capabilities**: `WebFetch`, `WebSearch`, `Skill({...})`, and `mcp__typefully__*` replaced with plain descriptions. The Typefully names were stale on Claude Code too.
  - **macOS-only commands**: clipboard fallbacks for Linux, Windows, and headless agents (paste, ingest); faster-whisper off Apple Silicon (watch-video); `xdg-open` notes.
  - **loopify** (v0.2.0): new other-hosts path: the host's scheduled tasks, cron/launchd/systemd, or GitHub Actions running a headless agent CLI (`claude -p`, `codex exec`, `cursor-agent -p`).
  - **skillify**: new skills are checked against the portability rules.
  - **Descriptions**: nine ran over the Agent Skills spec's 1024-char limit; all trimmed.
- New `scripts/check_portability.py` + GitHub Action, the portability rules in ARCHITECTURE.md, and `MAKERSKILLS_MEMORY` in INSTALL.md.
- `marketplace.json` was still at 1.5.1; both manifests now read 1.7.0.

## [v1.6.0] — 2026-09-04

### Added
- **New skill: `ingest`** (v0.1.0) — raw human input → structured work. Paste a call transcript (Grain, Zoom, Granola, Fathom), a client text, an email, or a voice-memo dump and get: decisions, action items split mine/theirs, one GitHub issue per bug/feature request filed in the right repo, a vault capture in second-brain's `raw/` schema, and a reply drafted (never sent) in the sender's channel and tone. Person→project routing lives in a private `$MAKERSKILLS_CONFIG/ingest/people.yaml` (unknown senders get asked about once, then remembered). Includes a name-verification rule for transcript-mangled proper nouns and duplicate-search before filing. Born from session mining: this relay-hub flow was re-briefed manually 10+ times in two months. 20 → 21 skills.

---

## [v1.5.1] — 2026-08-17

### Changed
- **`second-brain` v0.2.0 + `company-brain` v0.3.0** (#25) — new **Multi-writer git sync** sections: the git remote as a capture API for remote agents (via the git host's API or an MCP layer like [Executor](https://executor.sh)), pull-before-write discipline (`git pull --rebase --autostash`), Obsidian Git plugin settings (auto-pull on, auto-commit off), and append-mostly agent commits that keep multi-writer vaults from diverging. Also fixes a duplicated `## Notes on quality` heading in second-brain.

---

## [v1.5.0] — 2026-08-12

### Added
- **New skill: `maker-council`** (v0.1.0, closes #1) — your personal board of advisors, simulated. Eight founders/operators whose lenses collide on purpose: Jason Fried (calm/profitable), Elon Musk (first principles/urgency), Jeff Bezos (decision doors/long-term), Jensen Huang (flat org/strategic pain), Bob Iger (big bets/creative respect), Paul Graham (default alive/unscalable things), Naval Ravikant (leverage/productize yourself), Sara Blakely (bootstrap/sell first). Seats 3–5 by question type with a **designated dissenter** (an agreeing council is a mirror, not a board), grounds every take in documented frameworks via per-member dossiers, optional live-research pass through `deep-research`/`watch-video`/`last30days`, maps the disagreements, and synthesizes a chair's call that usually hands off to `/decide`. Strict grounding rules: labeled as simulation, no fabricated quotes, no invented endorsements, extra care for living members. Custom bench members + session archive live in `$MAKERSKILLS_CONFIG/maker-council/`. Adapted from the shipped `marketing-skills:marketing-council` (same author) with an operator bench and makerskills conventions. 19 → 20 skills.

### Changed
- **`domain` v0.2.0** (#22) — registry-truth patterns adopted from [iannuttall/unclaimed](https://github.com/iannuttall/unclaimed). RDAP hardening (always send a User-Agent; 404 ≠ available — reserved/blocked/premium-unsold names also 404, so confirm via whois; IANA bootstrap caveat + direct `.io`/`.so` endpoints), whois classification ordering (registered signals before available signals — parked domains say "available for sale") + reserved-name detection, IANA-referral whois-server discovery for any TLD, new **Step 7a liveness probe** (dead/parked/live classification of taken domains → outreach + marketplace leads without scraping), new **Step 7b drop-watch** (~80-day post-expiry drop estimate, backorder guidance), a three-state AVAILABLE/TAKEN/UNKNOWN rule (timeouts are never "available"), and optional `npx unclaimed` for bulk multi-TLD sweeps.
- **`vibecad` moved out** (closes #18) — extracted with history to its own repo (`coreyhaines31/vibecad`, private for now). Its changelog entries below remain for the record.

### Added, then moved out with `vibecad` (kept for the record)
- **`vibecad` v0.3.0** (closes #15) — img2threejs integration: `references/showcase-template.html` (code-only procedural Three.js presentation scene — canvas wood grain, RoomEnvironment/ACES studio lighting, turntable — with the model factory driven by exact vibecad dimensions instead of vision guessing) + Step 5 showcase workflow with the screenshot→vision-review→self-correct loop, and photo-in intake (img2threejs reconstructs the look, vibecad snaps it to buildable stock sizes). Cross-referenced as an external Apache-2.0 skill, not vendored.
- **`vibecad` v0.2.0** — shop package upgrade: `scripts/yieldopt.py` 1D cutting-stock optimizer (FFD + kerf + end-trim, whole-board handling, grouped cut patterns, saw-setting batches, offcut keeper list, `--json` mode), `references/shop-workflow.md` (design↔yield feedback loop incl. the stock/2 trap, cut-session sequencing, assembly-step design rules with per-step fastener schedules, consolidated hardware schedule). Battle-tested against the first real project's cut list, where it beat the hand plan's packing.
- **`vibecad` v0.1.0** (closes #7) — conversational parametric CAD via OpenSCAD. Describe a physical object in plain English → Claude writes a parametric .scad script → renders a 4-view preview set headless → iterate on feedback; the user never opens a CAD UI. Woodworking-first: nominal-vs-actual lumber tables, kerf-aware cut lists + stock shopping lists, board-foot math, ergonomic defaults. Also exports STL (3D print) and DXF (laser/CNC). Projects archive to `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/vibecad/projects/<slug>/`. Documents the macOS Gatekeeper silent-failure gotcha (unsigned cask → renders exit 1 with no output until dequarantined).

---

## [v1.4.0] — 2026-07-15

### Added
- **`decide` Q39 — opportunity cost** (skill v0.3.0, closes #11) — a reader on X pointed out the 37signals 38 never directly ask "if we say yes to this, what are we saying no to?" (nearest: Q36 return-on-effort, Q37 easier/harder). Added as a clearly-labeled **house addition** so the original 38 stay faithful to the source, and wired into triage: money decisions and big time/focus commitments now pull Q39.

---

## [v1.3.0] — 2026-07-14

### Added
- **New skill: `unstuck`** (v0.1.0, closes #9) — the roadblock antidote. When a solution seems impossible, it refuses to take no for an answer: classifies what kind of "no" you hit (assumption / framing / gatekeeper / tool / resource / physics), triages 3–4 lateral-thinking techniques from a 10-technique inventory (`references/techniques.md` — assumption autopsy, inversion, first principles, altitude shift, work-backwards, analogical transfer, constraint toggling, provocation, SCAMPER, interrogate-the-no), and enforces a 10-angle minimum before evaluating anything. **Agent-proactive by design**: agents run the fast path on themselves before reporting any dead end, so "that's not supported" always arrives with tried-angles receipts. Honest-exit guardrail: "the wall is load-bearing, reroute the goal" is a legitimate output, and a no from consent/law/ethics is a real no. Archives to `$MAKERSKILLS_CONFIG/unstuck/archive/` — a growing pattern library of which techniques crack *your* walls. Sits upstream of `decide` (generates options when there appear to be none; `decide` picks among them). 18 → 19 skills.

---

## [v1.2.0] — 2026-07-10

### Fixed
- **Archives moved out of the install tree** (closes #5; `decide`, `business-brainstorm`, `deep-research`, `personal-cfo`, `slide-deck` all → v0.2.0) — skills previously archived user state inside their own skill folder (`references/*-archive/`). Installers that re-sync skills from source (e.g. `npx skills add`) wiped the folder on upgrade, destroying the user's whole archive. Archives now live in `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/<skill>/archive/` (matching the public/private split ARCHITECTURE.md already documented), with a best-effort migration step: each skill moves old in-repo archive entries to the new location if they still exist (plugin/symlink installs keep them; an npx re-sync that already ran may have deleted them — that loss is exactly the bug this fixes going forward). Repo no longer ships INDEX.md seeds; `.gitignore` guards against old-style in-repo archives.
- **Gender-neutral prose** — skill bodies referred to the user as "he/his/him" in 16 places across 9 files ("capture his answers," etc.). All rewritten to they/their/the user.
- **`slide-deck` no longer hardcodes the author's identity** — the close-slide footer (`@coreyhaines · corey.co`) is now `<AUTHOR_HANDLE> · <AUTHOR_SITE>` tokens sourced from `$MAKERSKILLS_CONFIG/slide-deck/identity.yaml` (or asked once and saved); decks never ship with someone else's handle. Stray corey.co mentions genericized.

*Thanks to a user bug report for all three.* 🙏

---

## [v1.1.0] — 2026-07-06

### Added
- **`company-brain` trust levels + review mode** (skill v0.2.0, closes #3) — answers "what stops dumped-in info from poisoning context?":
  - `trust:` field on every structured-raw capture: `unreviewed` (default) / `verified` / `deprecated` / `superseded`. Named `trust`, not `status`, to avoid colliding with the lifecycle `status:` fields on `companies/` and `decisions/`. Files with no `trust:` field are treated as `unreviewed`.
  - **Query trust rules** — prefer `verified` + recent; never use `deprecated`/`superseded` as context; surface conflicts; flag low-confidence answers built mostly on `unreviewed` sources.
  - **New `/cb review` mode** — human triage queue (unreviewed captures + lint flags + lapsed review dates) with verify / deprecate / supersede / skip dispositions. Respects sensitivity levels; every non-skip disposition stamps `reviewed` + `reviewed_by`; saves a review summary to `outputs/` for an audit trail. Pair with `loopify` for a weekly cadence.
  - **Compile trust filtering** — deprecated/superseded sources excluded from wiki pages; pages built mostly on unreviewed sources get a warning callout.
  - **Lint check 13** — review backlog (>20 unreviewed files or no review pass in >1 month).
  - Deprecation replaces deletion — the "never delete raw files" rule stays intact.

### Fixed
- `company-brain` lint said "same six checks as second-brain" but second-brain has seven; company-brain additions renumbered 8–13.
- Meeting filename pattern and a `person-`/`people/` reference aligned between SKILL.md and schema.md.

---

## [v1.0.0] — 2026-07-06

Public launch. 🚀

18 skills for founders and indie operators, organized in five groups: meta (`skillify` / `toolify` / `loopify`), decision + strategy (`decide` / `business-brainstorm` / `deep-research` / `domain`), knowledge (`second-brain` / `company-brain` / `read-book` / `watch-video`), output (`jab-hook` / `slide-deck`), and operations (`pm` / `personal-cfo` / `company-cfo` / `paste` / `social-fetch`).

### Changed
- Genericized remaining brand mentions in `BACKLOG.md`, `ARCHITECTURE.md`, and `README.md` (follow-ups since v0.5.4).
- Version bumped to 1.0.0 — no breaking changes from v0.5.4; this marks launch stability.

---

## [v0.5.4] — 2026-07-01

### Fixed
Three follow-up issues surfaced by `codex review` on v0.5.3:

- **Missed brand mentions** — `skills/pm/references/boards.md` example row said `_example_magister_`, `skills/social-fetch/SKILL.md` + `references/output-schema.md` still cited `@coreyganim`, and `skills/watch-video/SKILL.md` + `skills/slide-deck/SKILL.md` still mentioned "Factory Floor." Genericized all four to placeholders.
- **`/pm setup` re-introduced personal data** — the setup mode instructed the agent to save new board mappings back to `references/boards.md` in the tracked repo, which would leak real business names + board IDs. Changed to write to `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/pm/boards.md`. Repo's `references/boards.md` is now clearly marked TEMPLATE only.
- **skillify cross-repo loop had two bugs** — (a) `yq` output includes a literal `~` in paths like `~/code/makerskills`, but the shell doesn't expand `~` inside a quoted variable, so `grep` looked under a directory called `~` and found nothing. Fixed by explicit `${raw/#\~/$HOME}` expansion. (b) The config path hardcoded `~/.config/makerskills`, ignoring users with `MAKERSKILLS_CONFIG` set to a different location. Both loops (`SKILL.md` + `references/update-propagation.md`) now honor the env var.

---

## [v0.5.3] — 2026-07-01

### Changed
- **Public-launch polish**: swept remaining personal brand names, partner names, and private-sibling references out of `EXAMPLES.md` and 8 skills (`business-brainstorm`, `pm`, `jab-hook`, `second-brain`, `company-brain`, `deep-research`, `personal-cfo`, `skillify`, `social-fetch`, `watch-video`) plus `ARCHITECTURE.md` and `README.md`. Placeholders (`<owner>`, `Property A`, `<person>`, etc.) replace anything user-specific.
- **`skillify`**: sibling repo list moved out of hardcoded prose into `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/skillify/repos.yaml`. `--cross-repo` propagation now iterates over the user's declared repos instead of a fixed list.
- **`business-brainstorm`**: portfolio-fit + distribution + opportunity-cost dimensions now load user-specific context from `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/business-brainstorm/portfolio.local.md` if present, instead of hardcoding one operator's businesses.
- **`pm`**: board config and team/partner overlay load from `${MAKERSKILLS_CONFIG:-$HOME/.config/makerskills}/pm/{boards.md, team.local.md}` — repo's `references/boards.md` is now just a template.

### Removed
- Dropped inline cross-references to `cf-skills` (a private companion plugin external users can't install) from `personal-cfo`, `jab-hook`, `company-brain`, `social-fetch`, `watch-video`, and `second-brain`. Fresh users no longer see "sibling for CF agency books" style references to something they can't get.
- Dropped `~/.claude/memory/feedback_cf_*.md` references from `jab-hook` — those are personal memory files, not portable.

---

## [v0.5.0] — 2026-07-01

### Added
- **`domain`** — 11-step `.com` domain-hunt workflow on Laura Roeder's "availability-first, never fall in love with a name" methodology. Multi-tool ensemble: Vercel CLI + `whois` (per-TLD server) + `rdap.org` (modern TLDs) + Domainr API + Namecheap API + `agent-browser` for USPTO trademark screening + click-through URLs for aftermarket marketplaces (HugeDomains / Afternic / Sedo / Dan). Handles bare-word + prefix/suffix brainstorming (`try/use/with/join/get/go/hey/the` + word, `word +ly/+ify/+labs`), budget filtering, negotiation guidance, social handle checks, and (on confirmation) purchase via Vercel or Namecheap. Ported from a personal slash command; generic for adopters.

### Changed
- `README.md` skill catalog now reflects 18 skills.
- `INSTALL.md` documents 4 new optional env vars: `DOMAINR_API_KEY`, `NAMECHEAP_API_USER`, `NAMECHEAP_API_KEY`, `NAMECHEAP_CLIENT_IP`.
- `makerskills-website` skills.ts updated to include `domain` (skill count 17 → 18).

---

## [v0.4.0] — 2026-07-01

### Added
- **`company-cfo`** — anonymized team-scope sibling to `personal-cfo`. Monthly snapshots + weekly cash pulse + scenario projector, applied to company books. Universal methodology preserved (transaction-sum EOM computation, categorization discipline, intramonth cycle-low tracking, cash floor discipline) — company-specific data stripped so any team can adopt.
  - Four modes: `monthly` (default, 7-phase workflow) / `weekly` (thin cash pulse) / `scenario` (ad-hoc projector modeling) / `pickup` (resume from prior run)
  - Data source pattern generalized across bank / payment processor / payroll / expense management. Wire via `/toolify`; schedule via `/loopify`.
  - First-run walkthrough seeds a per-company `CLAUDE.md` from `references/company-config-template.md`.
  - Ships with 3 references: `eom-cash-methodology.md` (the transaction-sum method + why walkback fails), `categorization.md` (lock categories for the fiscal year), `company-config-template.md` (seed for the per-company config).

### Changed
- New env var `COMPANY_CFO_ROOT` documented in `README.md` + `INSTALL.md`.
- `makerskills-website` skills.ts updated (16 → 17).
- Vocabulary file (`~/.config/youtubeskills/vocabulary.local.md`) extended with the "CFO family" — *"Personal CFO for your household. Company CFO for your business."*

---

## [v0.3.0] — 2026-06-30

### Added
- **`company-brain`** — team-scope sibling to `second-brain`. Structured raw dirs (`people/`, `companies/`, `meetings/`, `sops/`, `decisions/`, `customer-language/`, `recurring-questions/`, `sales-objections/`) instead of flat type-prefixed `raw/`. Multi-author attribution (`author:` stamp on every capture, cited in wiki `## Sources` sections). Sensitivity tagging (`internal` / `leadership` / `confidential`) respected in query mode. Optional auto-sync source recipes for Fathom / Gong / Granola / Slack / email / CRM (wired via `/toolify`, scheduled via `/loopify`).
  - Positioning line: *"Second Brain made YOU a knowledge worker. Company Brain makes your TEAM one."*
  - Operational backbone for the **Company Brain Setup** productized CF service (renamed from "Second Brain as a Service" for vocabulary consistency with the skill name).

### Changed
- New env var `COMPANY_BRAIN_VAULT` documented in `README.md` + `INSTALL.md`.
- `makerskills-website` skills.ts updated (15 → 16).

---

## [v0.2.0] — 2026-06-30

### Added
- **`skillify`** — consolidates the prior `create-skill`, `adapt-skill`, and `update-skill` into a single skill with mode routing. **CREATE** mode covers from-chat / from-video / from-dump / from-scratch input paths. **ADAPT** mode ports an external skill with three-bucket classification (keep verbatim / adapt / add), license check, and attribution file. **UPDATE** mode improves existing skills from learnings with cross-skill propagation, memory-vs-skill triage, and semver discipline. All original reference files preserved under `skills/skillify/references/` with mode prefixes.
- **`toolify`** — wizard for wiring up an integration, API, MCP server, or third-party service into a Next.js or Rails project. Handles auth, env vars, client wrapper, webhook signature verification, and smoke-test. Scoped tightly (Next.js + Rails) — supporting every stack would bloat the wizard.
- **`loopify`** — wizard for setting up an agent loop, cron-scheduled task, or recurring workflow. Judgment layer on top of `ScheduleWakeup` / `CronCreate` / built-in `/loop` — picks pattern (dynamic / cron / one-shot), tunes delay for cache windows (avoids the 5-minute cache-miss cliff), enforces idempotency, requires bail-out conditions.

### Removed
- `create-skill`, `adapt-skill`, `update-skill` — replaced by `skillify` (mode-routed).

### Changed
- `README.md` catalog reorganized: Meta section renamed to *"Meta — extend Claude Code (the -ify trifecta)"*. All cross-references in other SKILL.md files updated (e.g., `watch-video` now references `skillify from-video` instead of `create-skill from-video`).
- Vocabulary moat strategy: the trifecta names (`skillify` / `toolify` / `loopify`) added to `~/.config/youtubeskills/vocabulary.local.md` for consistent use in YT scripts + descriptions. See `~/Corey's Projects/wiki/Founding Marketing Frameworks.md` for the broader vocabulary strategy.

### Constraints (documented, self-imposed)
- **Rule of 3**: the `-ify` family stays at exactly three. Resist Hookify / Configify / Memorify temptations.
- **No backward-compatibility shims** on the rename. Clean cutover per repo's public flip date (2026-06-28) — audience small enough that no shim is needed.

---

## [v0.1.0] — 2026-06-28

Initial public release. 15 skills across 5 families:

- **Meta — manage skills themselves**: `create-skill`, `adapt-skill`, `update-skill` (consolidated to `skillify` in v0.2.0)
- **Decision & strategy**: `decide` (37signals framework), `business-brainstorm` (9-dimension pressure-test), `deep-research` (multi-source with citations)
- **Knowledge & content consumption**: `second-brain` (Karpathy LLM Wiki over markdown vault), `read-book` (PDF/EPUB/MOBI notes), `watch-video` (transcript/visual/multimodal)
- **Output & creative**: `jab-hook` (Gary Vee's rotation on X + LinkedIn via Typefully), `slide-deck` (branded React decks with Playwright export)
- **Operations & utilities**: `pm` (Kanban + Eisenhower, tool-agnostic adapters), `personal-cfo` (household financial scenarios), `paste` (clean terminal output for 9 destinations), `social-fetch` (normalized fetcher across 10 social platforms)

Public flip on 2026-06-28 via `git filter-repo` history scrub — personal data (Typefully IDs, portfolio properties, voice overlays, archives) migrated to `~/.config/makerskills/` (gitignored, on-disk only). Repo pattern locked: **public + generic code + private personal-config layer**.

Documentation established: `README.md` skill catalog + architecture, `INSTALL.md` env vars + runtime dependencies, `LICENSE` (MIT), `BACKLOG.md` skill shortlist + brainstorm candidates.

---

## Unreleased

Tracked in [`BACKLOG.md`](./BACKLOG.md). No confirmed next release yet — candidates include `weekly-review`, `daily-startup`, `release-notes`, `model-select`.
