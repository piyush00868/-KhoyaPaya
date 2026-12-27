# KhoyaPaya | Codex implementation specification

**Solo buildathon · Campus & Community · Piyush Kumar**  
[GitHub repository](https://github.com/piyush00868/-KhoyaPaya) · Serverpod Cloud project `khoya-paya`

## 1. Codex assignment

> Read this file and README.md. Implement KhoyaPaya end to end in this repository. Start with a working React page served by Serverpod and a live API check. Continue through reporting, matching, private claims, tests and the deployment checklist. Run the checks, fix failures and report what you verified. If a credential or cloud session is missing, finish independent work and give the exact remaining step. Keep going until the working application and its verification are complete or a specific external dependency blocks further progress.

Inspect the current branch, working tree and any repository instructions first. Preserve existing work. Make small, meaningful commits after tested milestones. Follow the owner's instructions for pushes and live releases. Never commit credentials, local databases, user uploads or private demo data. Keep this specification in the repo.

**Success in one minute.** A student loses black earbuds in the library. A second student finds “wireless earphones” in the reading room. They use different browsers. KhoyaPaya suggests the connection, explains why, lets the owner privately describe a hidden detail, and helps the finder return the item. Refreshing either browser preserves progress.

## 2. Scope and stack

| Area | Decision |
| --- | --- |
| Browser | React, strict TypeScript, Vite, Tailwind CSS, npm |
| Server | Dart and Serverpod 4.x, JSON HTTP routes on the built-in web server |
| Data | PostgreSQL, Serverpod models and versioned migrations |
| Matching | OpenAI Responses API from Dart, with a deterministic local fallback |
| Delivery | One Serverpod Cloud project serving the React build and API on the same origin |
| Development | Windows PowerShell first, reproducible scripts and committed lockfiles |

**Fixed constraints.** Deploy to the existing `khoya-paya` project. No Vercel, Netlify, separate Node backend, SQLite, or Flutter UI. Flutter SDK is a local CLI prerequisite. Use the actual project configuration and Cloud console as the source of truth. The GitHub repo name starts with a hyphen. Keep that name unchanged.

**MVP defaults.** One campus, English UI, campus dates in Asia/Kolkata, no signup. Each browser has its own private activity view. Exclude chat, maps, real-time sockets, email, native apps, admin dashboards and multi-campus support. Defer extras until the complete return flow passes.

## 3. First working deployment

1. Start inside the checkout. Check the tools below. The last reported Windows setup had Serverpod CLI 4.2.0 and Dart 3.14.1. Flutter was missing from PATH. Recheck before installing anything.
2. If Flutter exists at `E:\flutter\bin\flutter.bat`, prepend its bin directory to the current shell's PATH. If installed elsewhere use the actual directory. Add `%LOCALAPPDATA%\Dart\install\bin` for tools installed via `dart install` when needed. Use the [Windows instructions](https://docs.flutter.dev/install/manual) if Flutter is absent. Keep React as the UI. No Android or iOS toolchain is needed for the demo.
3. Create the server once if absent. Check `serverpod create --help` against the installed version. Start with the server template, PostgreSQL enabled and the web server enabled for a website. Skip Flutter web scaffolding, Redis and account auth. Use the generated package structure. Avoid nested Git repositories.
4. Create `frontend/` alongside the generated Dart project. Add a small responsive React screen that fetches `GET /api/health`. Return JSON with service name and status, without secrets. Package the production build and test it through the Dart web server immediately.
5. Follow section 9 for an early deployment check when authorized. If Cloud access is blocked, keep working locally and record the blocker.

**PowerShell preflight**

```powershell
git status --short
node --version
npm --version
flutter --version
dart --version
serverpod version
serverpod doctor
```

**Initial scaffolding commands** — run only for missing projects, from the checkout root.

```powershell
serverpod create khoya_paya --template server --no-interactive --database --no-redis --no-auth --website --no-webapp --ide none
npm create vite@latest frontend -- --template react-ts
```

Use a Vite version compatible with the installed Node LTS. Install Tailwind using its Vite integration. Commit the lockfile. In the generated server package, run `dart pub get` and `serverpod generate`. After model changes run `serverpod create-migration`, inspect the SQL, and test migrations on a clean local database. Use `dart run bin/main.dart --apply-migrations` from the server package when supported by the scaffold. Prefer its generated PostgreSQL development settings. Use Docker Compose only if the checked-in setup needs it.

Write down the actual server package path, ports and tested commands in the README. Provide repeatable frontend scripts for `dev`, `build`, `lint`, `typecheck`, `test` and packaging the web build. Keep the packaging script cross-platform.

## 4. What students see

Open directly on **Browse**. Display the KhoyaPaya wordmark, Browse, My activity, and two clear actions, **I lost something** and **I found something**. Use a compact, mobile-first layout with a warm light background, dark ink, teal actions, and text-labelled Lost and Found badges. Keep the first useful report visible without a large marketing banner.

| Screen | Required behavior |
| --- | --- |
| Browse | Search title, description and area. Filter All / Lost / Found, category and area. Show newest open reports first, 20 per page, with Load more and Clear filters. |
| Report form | Preselect the chosen kind. Ask for a short title, category, public description, broad campus area, date and optional photo. Preview and remove the photo. Say what will be public before submission. |
| Report detail | Show photo or category placeholder, badge, title, description, area, date and current status. Show the next permitted action. Keep private fields out of public pages. |
| Possible matches | After a successful report, show up to three relevant opposite reports with short reasons. Let users revisit results from My activity and browse manually if nothing matches. |
| My activity | Show my reports, incoming claims and claims I sent. Provide refresh, pending decisions, private pickup instructions, withdrawal and return controls as applicable. |

Preserve form values on errors. Prevent duplicate submission, show a saving state, and focus the first invalid field. Provide useful empty, offline, loading, retry and success states. Make labels, focus, status announcements and keyboard navigation accessible. Test at 360 px and 1440 px with no horizontal scroll. Use clear text alongside color and meaningful image alternatives.

### Report rules

- Use `lost` or `found`. Title 3–80 characters, description 10–500, broad area 2–60. Trim and validate in both UI and server. Require a valid local date no later than today. Store event date separately from UTC audit timestamps.
- Offer Electronics, ID & cards, Keys, Bags, Books, Clothing, Bottles and Other. Start with Library, Reading room, Hostel, Canteen, Academic block, Sports ground and Other. Treat these as editable demo areas. Let Other accept a broad label.
- Prompt students to keep one distinguishing detail private. Block obvious emails, phone numbers and long ID numbers in public text. Explain that public photos must exclude faces, barcodes, IDs, serial numbers and identifying details. Disable photos for ID & cards.
- Accept one JPEG, PNG or WebP up to 3 MiB. Check the request limit before buffering, verify the image by decoding, bound pixel count, strip metadata and re-encode to a thumbnail up to 960 px and 300 KiB. Reject invalid files clearly. For this demo store only the sanitized thumbnail in a separate PostgreSQL row. Serve bytes through a dedicated route. Exclude binary data from feed JSON.

## 5. Ownership and handover

Use a server-issued, random opaque session cookie for this MVP. Store only its digest on the server. Set HttpOnly, SameSite=Lax, Path=/ and Secure in production. Expire after 30 days. Explain before posting that clearing site data, changing browsers or letting the session expire loses management access. No account recovery in the demo. Recheck these defaults before a real campus rollout.

1. **Request a claim.** On an open found report, a different session can select an existing matching lost report it owns or create one and return to the claim. Accept a private proof description of 10–300 characters. Example question — “What is written inside the case?” Never display the answer on a public card.
2. **Review.** Only the finder can read incoming proof and approve or decline. The claimant sees their own claim status. Neither a suggested match nor an AI response may authorize a claim. Permit one pending claim per lost/found pair and prevent self-claims.
3. **Arrange pickup.** Approval requires a short private pickup note with a public meeting point and time. Show it only to the two participants. Avoid personal contact details or residential addresses. Mark both reports `held` and decline competing pending claims touching either one in the same transaction.
4. **Close.** After in-person verification, the finder alone marks the pair `returned`. Before return, either participant may cancel the approved claim to reopen both reports. A claimant may cancel a pending request. Report authors can withdraw open reports, cancelling associated pending claims. Clear private proof and pickup notes when their claim reaches a terminal state.
5. **Handle races.** Lock the two reports in a stable order, recheck ownership and state in one transaction, and enforce uniqueness for active approvals. A competing approval receives HTTP 409 and a refresh prompt. Public lists and matches exclude held, withdrawn and returned reports.

## 6. Data and HTTP contract

Define persisted models in the generated server package. Use public opaque IDs, foreign keys, UTC timestamps and migrations. Implement the following logical records using the project's Serverpod conventions.

| Record | Essential fields |
| --- | --- |
| Session | ID, token digest, expiry |
| Report | ID, author session ID, kind, category, title, description, area, event date, state, normalized matching attributes, matching source, created/updated times |
| Photo | Unique report ID, sanitized bytes, content type |
| Claim | ID, lost report ID, found report ID, claimant session ID, private proof, private pickup note, state, created/updated times |

Report states are `open`, `held`, `returned`, `withdrawn`. Claim states are `pending`, `approved`, `declined`, `cancelled`, `returned`. Index active report lookup, author activity and both sides of the claim relationship. Keep private fields out of public JSON by constructing explicit response objects.

| Route | Contract |
| --- | --- |
| `GET /api/health` | Lightweight service check. |
| `GET /api/reports` | Accept q, kind, category, area and cursor. Return public items and nextCursor. |
| `POST /api/reports` | Multipart form with report fields and optional photo and processing choices. Assign author from cookie. Return 201 and the saved report ID. |
| `GET /api/reports/:id` and `GET /api/reports/:id/photo` | Return public report details or image for open reports. Restrict closed records to participants. |
| `GET /api/reports/:id/matches` | Author only. Return current suggestions, matching source and evidence. |
| `GET /api/me` | Return this session's reports and authorized claim views. Initialize the session if needed. |
| `POST /api/claims` | Accept lostReportId, foundReportId and proof. Verify ownership and create a pending claim. |
| `POST /api/claims/:id/decision` | Finder only. Accept approve with pickupNote, or decline. |
| `POST /api/claims/:id/cancel` and `POST /api/claims/:id/return` | Apply the permission and state rules in section 5. |
| `POST /api/reports/:id/withdraw` | Author only, open reports only. |

Initialize the session with `/api/me` on page load before writes. Use relative `/api` requests. Proxy them in Vite development to Serverpod's configured **web** port. Register JSON routes and an API-only 404 before the SPA fallback. Validate origins for state-changing requests, authorize every resource server-side and rate-limit reports and claims. Parameterize queries and render user content as text. Never log cookies, proof, pickup notes, uploaded bytes, secrets or raw AI payloads. Send `Cache-Control: private, no-store` for session-specific and sensitive responses. Use a consistent JSON error envelope with code, message and optional field errors. Handle 400, 403, 404, 409, 413, 415 and 429 without exposing stack traces.

## 7. Matching that survives a failed API call

**Save the report first.** Matching failure must never undo a successful submission. Allow at most one enrichment request per saved report, with a 5-second timeout. Persist a basic match profile even if enrichment fails. The next visit to matches must include newly submitted candidates in either reporting order.

- Extract local attributes first. Normalize case, punctuation, plural forms and synonyms such as earbuds / earphones / buds. Map Reading room and Library to the same demo zone. Keep an explicit list of aliases and test it.
- When configured, use the OpenAI Responses API in the Dart backend to extract a normalized item type, color, brand and up to five public descriptors. Use a configurable compatible model, strict structured output and `store: false`. Treat report content as untrusted data. No tools or external actions. Only send public item text and, with separate opt-in, a sanitized non-ID photo. Disclose the processing before submission and allow local-only matching. Never send claim data or session identifiers.
- Validate the response against the schema, ignore unknown attributes and prefer explicit user facts over guesses. Persist features once. On missing credentials, opt-out, timeout, refusal, quota or invalid output, retain the local attributes. Never call the model for each feed read or report pair. Label results “AI-assisted” only when model attributes contributed, otherwise “Basic match”.
- Compare only open reports of opposite kinds from different authors. Exclude a found date before the loss. Start with candidates in the same category or with the same normalized item type. Never treat two missing fields as a match.
- Start with **4** points for the same normalized item type, **2** for matching color, **2** for matching brand, **2** for the same area or **1** for the same zone, **1** for dates within three days and **1** for a shared distinctive descriptor. Require matching item type or matching brand plus category, and at least **6** points. Break ties by smaller date gap, then most recent report. Show at most three. Generate plain reasons from verified overlaps. Never present scores as probabilities or proof of ownership.

When the key and model are available, exercise a real request with synthetic data and verify that a paraphrased report is matched. Keep `OPENAI_API_KEY` in a server-only secret and `OPENAI_MODEL` in server configuration. Supply a placeholder-only environment example. Keep all secrets out of frontend code, `VITE_*`, source control, screenshots and logs. A working basic demo without a key is required. Track real AI verification separately.

## 8. Build order and verification

Keep each milestone runnable. Use a fake model adapter for automated tests, a temporary test database and two isolated browser contexts. Work through these gates in order.

| Stage | Acceptance check |
| --- | --- |
| 1. Foundation | TypeScript and Dart build. Serverpod serves the React page. Health returns JSON. Refreshing a deep link works. Unknown API paths return JSON 404. |
| 2. Reports | Both kinds can be saved and found in search. An empty database shows how to post the first report. Invalid dates, oversized or disguised uploads and any photo in ID & cards are rejected. Restart the server and verify persistence. |
| 3. Matching | Test the example below, reversed submission order, a different item, a found date before loss, missing fields, no candidate, and an API timeout. Distinguish real enrichment from fallback. |
| 4. Claims | Test self-claim rejection, duplicate submission, wrong-session access, concurrent approvals, cancellation, withdrawal and completed return. Inspect public responses from a third session for private data leaks. |
| 5. Release | Smoke-test the packaged app on mobile and desktop. Verify the Cloud Web URL and health route. Record any test that could not run and why. |

Run frontend lint, typecheck, tests and production build. Run Dart format checks, `dart analyze` and `dart test` in the relevant packages. Include automated tests for the matcher and permission/state transitions, plus a reproducible browser checklist or browser test. Fix regressions before marking a milestone complete.

### One-minute demo

Use fictional data in two browser profiles. Both reports use today's campus date. These steps work without paid API access.

1. **A** posts “Black wireless earbuds” in Electronics, Library. **B** posts “Black earphones” in Electronics, Reading room. Both give a short public description and leave out the private mark.
2. **A** refreshes My activity and opens suggested matches. The black earphones appear with reasons. An unrelated blue bottle should never appear.
3. **A** submits “A small green star is drawn inside the lid” privately. **B** checks the detail, approves and gives a pickup point. **A** refreshes to see it. A third session cannot read the note.
4. **B** confirms the simulated handover. Both reports leave Browse. Refresh both activity screens to verify the returned state.

Never seed a public deployment automatically. Use disposable test data and clean up demo records through supported actions.

## 9. Serverpod Cloud release checklist

- [ ] **Package React.** Build with Vite and copy only its production output into a dedicated directory such as `web/khoyapaya/` inside the generated server package. Clean only that destination. Use Serverpod's `SpaRoute` to serve it at `/`. Remove conflicting starter routes. Verify the built `index.html`, hashed assets, API behavior and direct navigation locally with Vite stopped.
- [ ] **Check upload rules.** Ensure the compiled assets are included by the Cloud packager even when Git ignores them. Override relevant exclusions in `.scloudignore`, preserving secret exclusions. Include migrations and necessary runtime assets. Exclude `node_modules`, credentials, tests' private fixtures and local data. Add a repeatable pre-deploy hook or wrapper that rebuilds React and fails on build or copy errors.
- [ ] **Check the target.** From the generated Serverpod project root, inspect any existing `scloud.yaml` and verify the project ID. Use the owner’s authenticated Cloud session. The optional docs MCP does not authenticate deployments. Confirm PostgreSQL is enabled. Never create a duplicate project, change billing, or publish to another target. Use Cloud secrets for the optional API key.
- [ ] **First launch.** If unlinked and deployment is authorized, run `serverpod cloud launch` and select the existing `khoya-paya` project. This command can publish immediately. If it is missing from the account, pause the release and report the mismatch. Once linked, preview upload contents with `serverpod cloud deploy --wet-run --show-files` before subsequent releases, then run `serverpod cloud deploy` for changes.
- [ ] **Verify the real URL.** Open the Web URL printed by the CLI in a fresh browser. Confirm the React app, a hard refresh on a report, `/api/health`, persistent data and the two-profile flow. Check deployment logs if anything fails. Never guess a live URL or claim success from a build alone.

## 10. Handoff

Update README.md to match what shipped. Include the problem, actual stack and paths, setup and test commands, optional secret names, first deployment and redeploy steps, demo script, real screenshots when available, and the verified Web URL. Keep unchecked tasks visible. Correct any stale instruction to create a second Cloud project. Document browser-session limitations and basic matching mode.

Finish with a short report of changed files, commits, tests run and results, Cloud status, verified URL if live, whether real OpenAI matching was exercised, and any specific remaining blocker. Never fabricate a successful check.

### Implementation references

- [Serverpod installation and diagnostics](https://docs.serverpod.dev/installation) · [Project templates](https://docs.serverpod.dev/concepts/cli/commands/create)
- [HTTP routes](https://docs.serverpod.dev/concepts/web-server/overview) · [Serving a React SPA](https://docs.serverpod.dev/concepts/web-server/single-page-apps)
- [First launch](https://docs.serverpod.dev/cloud/getting-started/launch) · [Deployment packaging](https://docs.serverpod.dev/cloud/concepts/deployments) · [Secrets](https://docs.serverpod.dev/cloud/concepts/passwords-secrets-env-vars)
- [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
