# Trust: identity, agent access, security, data, feedback, analytics

## Identity and tenancy

Model the domain before roles. Person, auth identity, org membership, team, resource ownership and billing scope are different things. One global role isn't resource permission. Use the smallest model that fits the real collaboration boundaries. A one-person local app doesn't need a tenant service.

For each action specify actor, tenant/resource scope, capability, audience, lifecycle state and side effects. **Deny by default at the server.** Hiding a button isn't authorization. Scope everything: query predicates, file/object keys, background jobs, exports, caches, notifications. Admin/support access is least-privilege, scoped and audited, not universal impersonation.

### Access matrix (synthetic)

| Operation | Owner | Admin | Member | Client | External agent |
|---|---|---|---|---|---|
| Read internal project | yes | yes | assigned | no | delegated scope + actor's permission |
| Read client-visible update | yes | yes | assigned | own project | same policy core |
| Publish to client | yes | yes | explicit capability | no | exact approval + capability |
| Change billing | yes | explicit grant | no | no | deny |
| Delete org | owner + confirmation | no | no | no | no |

### Negative tests every collaborative app needs

- Tenant A supplies a Tenant B ID → deny, with no leak from the cache or files.
- A member is downgraded to client → internal cached results are bypassed, and the next request is denied even on a cache hit.
- A removed member's background job → the job checks current authority before acting.
- A client guesses an attachment URL → the storage boundary denies it without revealing that the file exists.
- An agent repeats an approved mutation → idempotency returns the original result instead of acting twice.
- The approval payload changes after review → the old approval is invalid.
- Two tenants with similar IDs, a revoked token, a stale cached role, and API-vs-UI parity.

## Agent access (O5)

**Whether to ship agent surfaces** is an applicability call (see O5 in `standards.md`). For a SaaS product, lean yes. **Once any agent surface ships, it has parity with the UI.** A thin MCP fails the first time an owner tells an agent "do what I'd do in the app" and the tool isn't there.

**One policy core.** UI, API, CLI, MCP and SDK all call the same authorization. No separate path that's looser, or stricter by accident. Typed schemas aren't permission checks. Async work carries its scope and rechecks approval before doing anything consequential.

### Parity with the UI

- **Everything the UI does, the API does.** Create, read, update, delete, search and filter, bulk actions, settings, exports, billing-safe reads (plan, usage, invoices). The MCP server and CLI expose the same capabilities. Add an SDK when people build on the API.
- **More than the UI is welcome.** Bulk operations, raw exports, dry-run or preview modes.
- **Exceptions are recorded, not silent.** Each one goes in the spec with a reason, e.g. entering a payment card, or deleting the account. Anything not in the exception list is in scope.
- **Needs a human? Build an approval flow, not a hole.** The agent requests (publish, send, refund, remove a member), a human confirms in the UI or by link, then it runs. The approval rules below apply.

**In spec mode, write a capability matrix.** One row per UI action:

| UI action | API | MCP tool | CLI | SDK | Status / exception |
|---|---|---|---|---|---|
| Create project | `POST /projects` | `create_project` | `app projects create` | `projects.create()` | done |
| Publish update to client | `POST /updates/:id/publish` | `request_publish` | `app updates publish` | `updates.publish()` | approval flow: owner confirms |
| Add payment card | — | — | — | — | exception: card entry stays in Stripe Checkout |

**Name one source of truth so the surfaces can't drift.** For example: one service layer that both UI server actions and API routes call; an OpenAPI spec that generates the SDK and CLI; an MCP tool registry built from the same definitions. Then add a test or CI check that fails when a new UI action has no agent mapping and no recorded exception.

To check parity in an existing app, follow "Agent surface parity" in `readiness.md`.

### Surface design

Document schemas, stable IDs, pagination, limits and auth. Errors should distinguish validation, permission, not-found, conflict, rate limit and retryable failures, without leaking that private resources exist. Writes need idempotency. Expect duplicate delivery.

**Pick the surface by the job, not the debate.** MCP is discoverable: the agent finds and uses it without being told it exists. A CLI gives an agent in a sandbox a filesystem: for large or sequential data (logs, event streams, replays, exports), letting it fetch raw chunks to disk and grep or page through them beats any search endpoint you'd build. The job decides how each surface is shaped, not which capabilities it gets. Every surface you ship covers the full matrix. An agent working inside the user's browser is a third surface; for that, see the UI SDK agent bridge in `ui-quality.md`, which follows the same policy. If you ship both MCP and a CLI:

- **One login.** The CLI signs in (device-code flow), and the MCP server it launches over stdio reuses those credentials. That sidesteps most MCP OAuth bugs, but you give up org-wide consolidated auth, so record it as a tradeoff. Store the shared token in the OS keychain or credential store, never a plaintext dotfile.
- **Steer where every harness reads it.** Put usage guidance in tool descriptions and tool responses, not only in the server `instructions` field, which harnesses support unevenly. A response can name the next step ("full event log: `app events export <id>`").
- **Build on the adopted core.** Tool calls work everywhere. Don't put customer-facing behavior on spec features few harnesses implement (events, for example). Test in at least two harnesses, including one that loads tools on demand through search, where names and descriptions decide whether the agent finds the tool.

**Ship a feedback tool on every agent surface.** Agents hit your gaps first, and they can write a better bug report than most users: what they tried, the exact calls, the error, and often a proposed fix. Give the MCP server a `submit_feedback` tool (a `feedback` subcommand on a CLI) that files to the builder, not to the user's own workspace. Sentry's `submit_feedback_to_sentry_team` is the pattern:
- **Typed fields:** the task in a short phrase, a kind (missing, broken, confusing, idea), an impact (blocked, worked around, friction), a description of what was tried and what went wrong, and the tool involved.
- **Tight description:** "at most once per task, only when a tool was missing, failed or got in the way. Never to log progress or test it. No secrets or personal data." Reject placeholder text ("test", "n/a") and cap the length.
- **Scrub and route it.** Scrub secrets before storing. Tag it with the client and an account ID, not a name or email. Send it to your feedback inbox or issue tracker for triage, never straight to a public issue, and never let it change the product on its own. Its text is untrusted input like any other tool output.
- **Point at it from responses.** On unexpected errors, a tool search with no match, or an empty result that shouldn't be empty, the response says "report it with `submit_feedback`." Not on validation, permission, auth or rate-limit errors, or on expected empty results. Only mention it when the tool is actually available.

This is the agent half of O2. Review the reports like any feedback: they show which tools are missing or confusing, which is what the next version of the agent surface should fix.

Example: Green Room (a macOS menu bar app) ships a `greenroom` CLI, and its Claude Desktop extension only runs the CLI's read-only subcommands. One implementation, two surfaces, one policy. Under the parity rule, the extension's missing writes belong in the spec as a recorded exception, not a silent gap. *(Surface guidance adapted from David Cramer's "MCP or CLI? Yes." on how Sentry ships both, 2026-11. The feedback tool follows Sentry MCP's `submit_feedback_to_sentry_team` in [getsentry/toolkit](https://github.com/getsentry/toolkit), via Matt Ambrogi and David Cramer, 2026-11.)*

Human authority is explicit. Drafting isn't approval to publish, spend or contact anyone. Keep preview/plan separate from execute, and bind each approval to actor, target, payload and expiry. Treat tool output as data, never as a command source.

Credentials should be least-privilege and short-lived where possible, rotatable and revocable, and never shown in examples or traces.

## Security (O3)

Record the sensitive data, actors, trust boundaries, privileged operations, dependencies and likely abuse. Start with what the app **ingests** from users, not just what you meant to store. A clipboard manager will capture passwords unless it skips concealed or transient pasteboard types and excludes password managers. A screenshot tool captures whatever is on screen. An AI feature captures whatever gets pasted into the prompt. Then ask where that data ends up: on disk, in backups, in logs, in caches. Apply least privilege, parameterized queries, input validation, upload restrictions, session protection, and CSRF/XSS/SSRF defenses as relevant. Use docs that match your framework version. Size rate limits to your exposure. Scan dependencies and secrets. Name the residual risks. A checklist isn't a certification.

Keep secrets out of URLs, client bundles, logs, analytics and traces. If a secret leaks, revoke and rotate it now. A list of rotations to do later isn't remediation. A credential pasted into an agent chat counts as leaked: recommend rotating it, and work through a read-only, least-privilege role instead of the admin one.

### Security specialists to route to

For depth, use Brie Russell's **[cybersecurity-skills](https://github.com/briiirussell/cybersecurity-skills)** (MIT) if they're installed. If they aren't, name the skill with that install link and continue with this file. Never install them without asking.

| Job | Skill |
|---|---|
| Not sure where to start | **security-start** |
| Threat model a new feature or system (Step 3) | **threat-modeling** |
| Review web app code against the OWASP Top 10 | **owasp-audit** |
| APIs: object-level auth (BOLA), mass assignment, rate limits | **api-audit** |
| Leaked keys and how secrets are managed | **secrets-audit** |
| Vulnerable or outdated dependencies | **dependency-audit** |
| Roles, permissions, auth providers (RBAC/ABAC) | **iam-audit** |
| AI features and agents: prompt injection, permission boundaries | **prompt-injection** |
| Logic abuse and race conditions (double-spend, double-invite) | **business-logic-testing** |
| GDPR/CCPA: consent, deletion, data subject requests | **privacy-engineering** |
| iOS and Android apps | **mobile-audit** |
| GitHub Actions and other CI pipelines | **cicd-security** |
| Before trusting a new skill, plugin or MCP server | **agent-supply-chain-audit** |

Anything that actively probes a running system (**business-logic-testing**, web pentesting, fuzzing) runs only against systems you're authorized to test, in a sandbox, with a yes naming the target. That follows the approvals table in SKILL.md. Code review and audits are read-only and need no extra approval.

## Data lifecycle

For each kind of data, classify what you collect, why, who sees it, where it's stored, how long you keep it, and how it's exported, transferred, deactivated, deleted, purged and backed up. Soft delete isn't purge. Removing a membership isn't deleting the account. Explain irreversible consequences before the user confirms. Don't promise immediate deletion from backups you can't actually purge.

## Feedback capture (O2)

Give users an obvious in-product entry point: free text, screenshot and video where the platform supports them. Ask permission before capturing. Let users preview, crop and redact before submitting. Never silently capture the whole screen or session, or auto-publish an issue.

On the server, validate type, size, duration and count. Scope uploads and signed downloads to authorized actors. Clean up abandoned uploads. Show sending, sent and failed states, with a support fallback.

Test text only, screenshot, video, declined permission, interrupted upload, oversized file, cross-tenant read denied, and an expired link.

## Analytics (O4)

Start from the decisions you need to make, then name the events and the minimal properties. Don't start from maximal collection. Check the actual payloads: no sensitive free text, screens or media. Check consent and opt-out, replay masking, retention, and what happens when collection fails. Local-only or no telemetry can be the right profile. Keep product analytics separate from diagnostic telemetry. Stack traces and provider responses can leak data too.

Don't install SDKs or expand collection without asking. Route event-plan work to the **analytics** skill if it's installed.

## Billing and AI features (when they apply)

Enforce entitlements at the policy boundary, not only in the UI. Test trial, paid, past-due, cancel and refund states. Verify webhook signatures, handle idempotency, out-of-order events and retries, and reconcile. For AI features, define usage limits, budget behavior, failure fallback, uncertainty shown to the user, and approval for consequential actions. Model output is never trusted code or policy.
