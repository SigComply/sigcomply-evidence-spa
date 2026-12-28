# SigComply Evidence SPA: agent instructions

Personal, machine-local instructions live in `AGENTS.local.md` (gitignored; may not exist). Read
it if it exists; it adds to and overrides this file. @AGENTS.local.md

SigComply runs in the customer's GitHub or GitLab pipeline (the `sigcomply-cli` repo), checks
cloud and SaaS configuration against SOC 2 and ISO 27001, and signs the evidence into storage the
customer owns. The CLI sends per-policy counts to SigComply Cloud (the private Rails dashboard).
This SPA has no backend and sends nothing to SigComply Cloud or anywhere else. For the other repos,
how they test the product together, contracts and push order, read the `cross-repo-testing` skill
(`.claude/skills/cross-repo-testing/SKILL.md`).

## How work happens here

- Agents do the whole SDLC: research, plan, tests, code, browser verification, docs, review and
  push. The human sets intent, approves plans and owns the decisions under "When to ask the human"
  in the `task-workflow` skill.
- Until public launch there are no users: commit and push internal work straight to `main`, no PRs.
  No backfills or backward-compat shims, except the CLI contracts below, which change in lockstep.
- A push to `main` that changes more than docs or agent files rebuilds and deploys the live public
  site (GitHub Pages) with the catalogs of the latest released CLI. `docs/WORKFLOW.md` "What a push
  to main triggers" owns the details; don't restate them elsewhere.

## Every task

Run the `task-workflow` skill (`.claude/skills/task-workflow/SKILL.md`). This repo's bindings (gate,
test layers, browser verification, doc routing, review lenses, operations) are in
`docs/WORKFLOW.md`. The `.claude/` files are shared byte-for-byte with the other four SigComply
repos (`.claude/README.md` lists the skills); put repo-specific rules here or in the workflow doc.

## Replies to the human

Keep chat replies short: answer the question, or say what you did, in a few plain sentences. This
overrides any longer report a skill asks for.

- Leave out background, process, review tallies and evidence unless the human asks for them.
- Always say what failed, what you skipped or couldn't verify, real defects you found and didn't
  fix, and any decision you need. A plan posted for approval stays complete.
- Bring up a related point only when it is important and would otherwise be missed for good: no
  CI job, test, alert or scheduled check would catch it, and the human may not know about it.

## Always-on rules

1. Verify by running, not by reasoning. Report failures and skipped steps plainly.
2. Write tests first. Never weaken, skip or delete a test to get green.
3. Change docs, agent-internal and customer-facing, in the same task as the code.
4. Make the smallest change that fixes the root cause. Note unrelated problems instead of fixing
   them. Comments explain why, not what.
5. Never bypass hooks (`--no-verify`, `LEFTHOOK=0`), force-push, or rewrite pushed history.
6. No secrets or real customer data in code, fixtures, logs or docs.
7. Breaking an invariant below is a stop-and-ask. So is a change that turns out much more complex
   than planned.
8. Run the full gate (`docs/WORKFLOW.md` "Gate") before every commit.
9. Nothing leaves the browser. Never add a backend, an upload, analytics, a third-party script or
   a network call that sends user data anywhere.
   - Only `fetchStatic` in `src/lib/static-fetch.ts` calls `fetch`, and only for `config.json` and
     `data/catalogs/<framework>.json` under the base path. ESLint bans `fetch`,
     `XMLHttpRequest`, `WebSocket`, `EventSource` and `sendBeacon` elsewhere in `src/`. Every other
     way to make a request is banned too, but lint won't catch it.
   - The built `index.html` carries a strict Content-Security-Policy with Trusted Types
     (`CONTENT_SECURITY_POLICY` in `vite.config.ts`, build only because the dev server injects
     inline scripts). Never loosen it to make a feature work, and never assign a string to
     `innerHTML` or a similar sink. `scripts/csp.test.ts` pins the exact policy.
10. Change a CLI contract (below) only together with the matching `sigcomply-cli` change.
11. Every user-visible flow has a Playwright spec in `e2e/`; a change to one updates or adds its
    spec in the same commit. That is the proof the flow works.
12. The code is source-available under the Elastic License 2.0 (`LICENSE`), like the CLI, not
    open source. Never call the SPA or the CLI "open source". `NOTICE` holds the copyright line,
    the Apache-2.0 cut-off and which files come from the CLI; keep `licenses/APACHE-2.0.txt`,
    which that cut-off refers to. The footer links to `LICENSE` so site visitors get the terms.
13. Also look at every change that can alter what the app looks like in a real browser, for visual
    and UX judgement only, again after review fixes (`docs/WORKFLOW.md` "Verify in the real
    product"). The browser is cmux (`docs/CMUX_BROWSER.md`). Run its setup check first; if you
    aren't inside cmux, ask the human to set it up rather than to click through the flow for you.

## Commands

Use the `.nvmrc` Node. If `node` isn't on `PATH`, prefix a command with
`mise exec node@$(cat .nvmrc) --`. npm refuses a Node or npm older than `engines` in `package.json`.

| Purpose | Command | Notes |
|---|---|---|
| Install | `npm ci` | |
| Dev server | `npm run dev` | http://localhost:5173, uses the committed catalogs; no CLI needed. |
| Unit tests | `npm run test` | One file: `npx vitest run <path>`. |
| Coverage | `npm run test:coverage` | Fails below the floors in `vite.config.ts`. |
| E2E | `npm run test:e2e` | Playwright, Chromium and WebKit, on a fresh Pages-like build. Browsers: `npx playwright install chromium webkit` once. |
| Lint | `npm run lint` | `eslint .`. No formatter. |
| Typecheck | `npx tsc -b` | No npm script. |
| Build | `npm run build` | `prebuild` runs `fetch-catalogs`: needs `sigcomply` on `PATH`, fatal on any error. |
| Build without the CLI | `npx tsc -b && npx vite build` | Skips `prebuild`; bundles the committed catalogs. |
| Refresh catalogs | `npm run fetch-catalogs` | Rewrites `public/data/catalogs/*.json` from the local CLI. |
| Check CLI goldens | `npm run check:goldens` | `-- --copy` refreshes them. `docs/TESTING.md` "CLI golden fixtures". |
| Full gate | see `docs/WORKFLOW.md` "Gate" | With and without the CLI. |

`docs/TESTING.md` covers `test:e2e:live`, `collect-form-links`, `verify-envelopes` and
`render-evidence-pdf`. `VITE_BASE_PATH` sets the base path (default `/`; the Pages build sets
`/<repo-name>/`). This repo has no tracked git hooks.

## Docs map

Read each before you do what it names.

- `docs/WORKFLOW.md`: before every task. Gate, CI and deploy, browser checks, doc routing. Its
  "Operations" section: before you check the live site, scheduled runs or alerts, or roll back.
- `docs/CONTRACTS.md`: before you touch `src/types/`, `src/config/`, `src/lib/verification/`,
  `src/lib/period.ts`, `src/lib/storage-path.ts`, the catalog validator, `public/config.json`,
  `scripts/fetch-catalogs.ts`, `scripts/verify-envelopes.ts`, `scripts/collect-form-links.ts`, a
  route, the base path, or what `/verify` shows or says.
- `docs/DEPENDENCIES.md`: before you add, update or remove a package, action, CI image or CI tool,
  or edit `.npmrc`.
- `docs/TESTING.md`: before you add or change tests, fixtures, goldens or `scripts/`.
- `docs/UI.md`: before you change markup or styles.
- `docs/CMUX_BROWSER.md`: before the browser check. Setup check, rules, commands, quirks. Shared
  byte-for-byte with the other SigComply web app repo.
- `README.md` (users and self-hosters), `SECURITY.md` (reporters and auditors; owns "What
  `/verify` proves"), `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/*`: customer-facing.
- In-app copy (form labels, upload-path screen, `/verify` verdicts): customer-facing.
- How to use the SPA is owned by the CLI guides `docs/guides/manual-evidence.md` and
  `docs/guides/verify-evidence.md` in `sigcomply-cli`. The README links there; don't copy them.

## Role and scope

Two independent client-side tools in one Vite bundle. The CLI never calls this app.

1. Form to PDF (`/`, `/evidence/:framework/:evidenceId`): the user fills a form for a catalog
   entry of type `declaration` or `checklist`, downloads `evidence.pdf` and uploads it to the
   folder the CLI reads. Entries of type `document_upload` (training certificates, HR exports,
   scanned documents) are filtered out; the user uploads their own file. Never add a form type for
   evidence that already exists as a file.
2. Verifier (`/verify`): checks a CLI-signed `EvidenceEnvelope` against the Ed25519 public key
   embedded in it, and optionally re-hashes a PDF against the manual record's `file_hash` (or any
   fan-out member's). No auth.

Both E2E repos run `scripts/verify-envelopes.ts` from this repo's `main`; the GitHub one also runs
`scripts/render-evidence-pdf.ts`. Their flags, input fields, output and exit codes are an interface.

## Contracts with sigcomply-cli

The catalog JSON, upload folder, default prefix, period keys, envelope, manual record payload,
canonical JSON, signature, run manifest and form deep link are shared with the CLI.
`docs/CONTRACTS.md` maps the files on each side.

- The signed bytes are `canonicalJSON({format_version, produced_at, records})`: keys sorted by
  code point (Go's UTF-8 byte order, `compareCodePoints`), no whitespace, `\u` escapes for
  control characters, U+2028 and U+2029 only, no HTML escaping, and numbers kept as their source
  lexeme (`parseJSONPreservingNumbers`). Pass the original envelope text to
  `verifyEnvelopeSignature`, never a re-serialised copy, or integers above 2^53 break.
- The app refuses any `format_version` other than `ENVELOPE_FORMAT_VERSION`.
- Golden fixtures pin these contracts. Never edit a golden or any other CLI-produced fixture by
  hand. CI can't see drift, so run `npm run check:goldens` whenever either side changes a contract,
  and refresh in the same task as the CLI change (`docs/TESTING.md` "CLI golden fixtures").
- The period agreement holds only for the CLI's default `calendar_quarter` calendar. The SPA cannot
  see a project's `fiscal_year` or `custom` calendar; those users take the path from
  `sigcomply evidence due --all` (the form's path note and the README "Use it" section say so).
- `public/config.json` is the only list of frameworks.

## Verifier limits

- A valid signature proves the records match the key embedded in the envelope, not who signed.
  The CLI makes a new key per file, so never tell users to check the key against a trusted one.
- The valid verdict calls the file "self-consistent". No verdict state may say "intact",
  "authentic", "tamper-proof", "proves" or "guarantee".
- Until the signature is valid, show no payload value outside the raw block labelled "Unverified
  file contents".
- `docs/CONTRACTS.md` "What `/verify` shows" has the rest. Keep the UI copy and `SECURITY.md` in
  step with it.

## Conventions

- UI primitives: `npx shadcn@latest add <name>` into `src/components/ui/`. Never hand-edit that
  folder. `shadcn` is not a dependency: it pulls a package with a high advisory that fails
  `npm audit`. Its CSS is vendored at `src/styles/shadcn-tailwind.css`. If `npx shadcn` re-adds the
  package, revert that.
- New PDF template: a `<Foo>Pdf.tsx` in `src/lib/pdf/`, wired in `renderEvidencePdf`. The PDF Info
  `keywords` string comes from `metadataKeywords()` in `src/lib/pdf/metadata.ts`; keep it stable.
  Values percent-encode `%`, `;` and `=` (`keywordValue`), so user text can't add a key.
- PDFs use only the embedded DejaVu Sans faces in `src/lib/pdf/fonts/` (registered in `fonts.ts`,
  loaded from the app's own origin on the first render). Never use the standard fonts: their
  WinAnsi encoding corrupts any name outside Latin-1. The form refuses text the faces can't draw
  (`font-support.ts`); after changing the fonts, run `npx tsx scripts/gen-font-coverage.ts`.
- Lazy-load `@react-pdf/renderer` inside the submit handler (`useEvidenceForm`).
- Crypto stays in `crypto.subtle`. No JS Ed25519 library, no polyfill.
- `/verify` verifies on parse with no button, and adds no JSON editor dependency.
- `FrameworkPickerDialog` opens only when `frameworks.length > 1` and nothing is stored, stays
  dismissible, and never gates `/verify`.
- `localStorage` keys use the `sigcomply:` prefix and are never compliance status. Read and write
  them through `src/lib/local-prefs.ts` or `device-memory.ts`, which survive storage that throws.
- Imports use `@/...`. No data-fetching library. `fetchCatalog` takes a framework only if
  `config.json` lists it and it matches `FRAMEWORK_PATTERN`, and checks the catalog with
  `validateCatalog`.

## Dependencies

`docs/DEPENDENCIES.md` has the controls and the update procedure.

- npm refuses versions published less than 7 days ago. Never bypass that except for a security fix
  that meets the age rule in the `review-security` skill, and exempt only that package.
- No git or URL dependencies. A new install script needs the human's approval.
- A `@playwright/test` bump also changes the Playwright image in `ci.yml` and `deploy.yml`.

## Gotchas

- `currentPeriod()` computes periods in UTC from the browser's clock, like the CLI's
  `CadencePeriod`, and `formatPeriodRange` prints the window in UTC. Never use local-time getters
  (`getFullYear`, `getDate`, date-fns `format`) for periods: a browser east or west of UTC would
  show another folder near every boundary. The CLI may still take the period from a run clock or
  the HEAD commit time that differs from the moment the form was filled.
- The form reads the clock once per download: the PDF's period is the period of its
  `completed_at`, and the upload screen keeps showing that period's folder. Don't take the
  period from the last render, or a boundary passing before the click splits the PDF from its
  folder.
- `useCatalog` resets `catalog` to `null` on framework switch; handle the loading state.
- `typescript` aliases the TS 6 API (needed by `typescript-eslint`) and `@typescript/native` is TS
  7, which `tsc -b` runs. Removing the aliases breaks `npm run lint`.
