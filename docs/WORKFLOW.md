# Workflow: sigcomply-evidence-spa

This file binds the shared `task-workflow` skill (`.claude/skills/task-workflow/SKILL.md`) to this
repo. Read it with `AGENTS.md` before step 1 of every task.

## What a push to main triggers

A push to `main` that changes more than docs updates the live public site. There is no staging
environment.

- `.github/workflows/ci.yml` runs on every push and pull request: `npm ci`, `npm run lint`,
  `npx tsc -b`, `npm run test:coverage`, `npx vite build` (committed catalogs) and
  `npm run test:e2e` (Playwright, Chromium and WebKit). A second job runs `actionlint` (pinned
  by sha256, with shellcheck on every `run:` script) over all workflows; any finding fails it.
- `.github/workflows/deploy.yml` (Build & Deploy to GitHub Pages) runs on every push to `main`
  except pushes that change only Markdown, `docs/`, `.claude/` or Vale files (`paths-ignore`),
  daily on a schedule ("Operations" below), and on `workflow_dispatch`. It doesn't wait for
  `ci.yml`: a red CI run does not stop the deploy of the same commit. Four jobs:
  - `build` (`contents: read`, checkout without persisted credentials, no npm cache): Gitleaks
    over the deployed tree as files (`gitleaks dir`; a finding stops the deploy, and a false
    positive gets an inline `gitleaks:allow` comment, since `.gitleaksignore` fingerprints name
    commits), `npm ci`,
    `npm audit signatures` (registry signatures), `npm audit --audit-level=high` (hard gate),
    install the latest `sigcomply` CLI release (resolved from `releases/latest` at run time; the
    tarball's SHA-256 must match the release's `checksums.txt`, and `gh attestation verify` must
    accept its build provenance from the CLI's release workflow, before it is extracted),
    collect the form links that CLI prints in a failed `check`
    (`npm run collect-form-links`, uploaded as the `form-links` artifact, not part of the site),
    `npm run build` with `VITE_BASE_PATH=/<repo-name>/`,
    copy `index.html` to `404.html` for client-side routes, then lint and
    `npm run test:coverage`. It hands `dist/` to the next job as an artifact.
  - `e2e` (in the `mcr.microsoft.com/playwright` image, so no apt mirror is involved;
    `docs/DEPENDENCIES.md` "Playwright image" says how to bump it): Playwright against that exact
    `dist/` (`E2E_DIST=dist`). Only a green run uploads `dist/` as the Pages artifact.
  - `deploy` (`pages: write`, `id-token: write`): publishes that artifact. It checks out nothing
    and runs no repo code.
  - `smoke`: runs `e2e/*.live.spec.ts` against the live URL: home loads a catalog, `/verify`
    verifies a CLI envelope, and every form link from the `form-links` artifact
    (`E2E_FORM_LINKS`) starts with the live URL and opens the form for its entry.
- Outside this repo, both E2E repos clone this repo's `main` on every run, including each CLI
  release gate. Both run `verify-envelopes`; the GitHub E2E release gate also runs
  `render-evidence-pdf`. They run them in a Node image pinned to the `.nvmrc` version. A change
  to those scripts' flags, input fields, output or exit codes turns their next run red and can
  block a CLI promotion. Raising `.nvmrc` or `engines` breaks their `npm ci` until they move
  their image.
- `.github/workflows/security.yml` runs on push to `main`, on pull requests and weekly: npm-audit,
  OSV, Scorecard, CodeQL, Semgrep, Trivy, Retire.js, zizmor, secret scan, ZAP, SBOM. The
  `npm-audit`, `semgrep` and `secret-scan` jobs are hard gates (the summary job fails on them).
  Semgrep fails on any finding of its rule packs; fix it, or mark a confirmed false positive with
  `// nosemgrep: <rule-id>` and the reason on that line; there is no `.semgrepignore`, so no file is
  skipped. In `secret-scan`, TruffleHog fails on a verified secret and
  Gitleaks on any finding; a confirmed Gitleaks false positive goes in `.gitleaksignore` (its
  fingerprint, with a comment saying why). The ZAP baseline (push to `main` and weekly, digest-pinned
  image) fails its own job on the `FAIL` rules in `.zap/rules.tsv`: the CSP meta tag,
  cross-domain scripts, known-vulnerable or dangerous JS; response headers only GitHub Pages can
  set are ignored. The summary job doesn't check ZAP, so a ZAP failure shows only on its own job.
  zizmor audits the workflows: fix a finding, or suppress it inline with
  `# zizmor: ignore[<audit>]` and the reason. Scorecard (push to `main` and weekly, not pull requests) scores
  the repo. Both send findings to code scanning. The rest are advisory. None of these jobs gates
  the deploy; Gitleaks and `npm audit` run again in `deploy.yml`'s `build` job, which does. It has no `paths-ignore`, so docs-only
  pushes run it too.
- `.github/workflows/docs-lint.yml` runs Vale at error level on `README.md`, `SECURITY.md` and
  `CONTRIBUTING.md`. A push or pull request that changes `.vale.ini`, `.vale/**` or the workflow
  itself lints all three. Otherwise it lints only the ones that changed.

Deploy facts that matter when you change the build:

- `prebuild` (`fetch-catalogs`) regenerates `public/data/catalogs/*.json` from the CLI on every
  deploy and fails the deploy on any error, including output that doesn't match
  `src/types/catalog.ts`. A CLI catalog change reaches the live site, without a commit here, on
  the first deploy after its release becomes Latest: at the latest the next daily run, sooner
  with `workflow_dispatch`. A CLI release candidate is a prerelease, which `releases/latest`
  skips. The same run opens that release's form links.
- `npm run build` overwrites `public/data/catalogs/` before the tests run, so the deploy tests the
  fresh catalogs: a CLI entry the form can't turn into a correct PDF fails it. Tests that name
  catalog entries use pinned copies instead (`docs/TESTING.md` "Pinned catalogs").
- No job in `deploy.yml` can push, so the regenerated catalogs are never committed. The committed
  copies are the dev and offline fallback and can lag the CLI without affecting production.
  Refresh them with `npm run fetch-catalogs`.
- A framework in `public/config.json` that the released CLI can't serve fails the deploy.

Watch the run to the end after every push:

```bash
gh run list --branch main --limit 5
gh run watch <run-id> --exit-status
```

When one goes red, use "Operations" below: "When a deploy is red" and "Roll back".

## Gate: run before every commit

With the `sigcomply` CLI on `PATH`:

```bash
npm run lint && npx tsc -b && npm run test:coverage && npm run build && npm run test:e2e
```

Without it:

```bash
npm run lint && npx tsc -b && npm run test:coverage && npx vite build && npm run test:e2e
```

If `node` isn't on `PATH`, wrap the whole chain, so every command in it gets the `.nvmrc` Node:

```bash
mise exec node@$(cat .nvmrc) -- bash -c '<the chain above>'
```

- `npm run lint`: `eslint .`. There is no formatter; don't add Prettier or Biome.
- `npx tsc -b`: the standalone typecheck. Faster than a build during the inner loop.
- `npm run test:coverage`: the Vitest suite with the coverage floors.
- `npm run build`: `prebuild` (`fetch-catalogs`) then `tsc -b && vite build`. It catches what the
  dev server's on-demand transpile hides.
- `npm run test:e2e`: builds `dist-e2e/` with the Pages base path and runs Playwright on it
  (Chromium and WebKit). Install the browsers once with `npx playwright install chromium webkit`.

`npm run build` fails at `prebuild` without the CLI by design: it never falls back to the committed
JSON, because that would hide stale catalogs. When you use the second chain, say in your report that
the catalog refresh was not exercised. A change to `scripts/fetch-catalogs.ts` or
`public/config.json` needs the CLI and the first chain.

To get the CLI, use a `sigcomply-cli` checkout next to this repo (`make build` there, then
`export PATH="$PWD/../sigcomply-cli/bin:$PATH"` here), or install a release as its
[install guide](https://github.com/SigComply/sigcomply-cli/blob/main/docs/guides/install.md) says.
`npm run build` rewrites `public/data/catalogs/` from that CLI. Don't commit catalogs that came from
an unreleased build.

In a sandboxed agent shell on macOS, two parts of the gate can be blocked:

- The `tsx` command fails with `listen EPERM`, which breaks `npm run build` at `prebuild`. Run
  `node --import tsx scripts/fetch-catalogs.ts && npx tsc -b && npx vite build` instead.
- `npm run test:e2e` fails when its server or a browser starts. Ask the human to run it outside the
  sandbox. If they can't, run every other step, and report E2E as deferred to `ci.yml`. A failed
  launch is not a pass, and not a reason to skip or weaken a spec.

When you change `README.md`, `SECURITY.md` or `CONTRIBUTING.md`, also run
`vale --minAlertLevel=error <files>`, the check `docs-lint.yml` enforces.

No git hook in this repo runs the gate. CI runs it again (`ci.yml`, and `deploy.yml` before
upload).

## Test layers

| Layer | Where | Run | Add one when |
|---|---|---|---|
| Unit (Vitest, Node) | Colocated `*.test.ts` next to the code (`foo.ts` → `foo.test.ts`), mostly `src/lib/`; `scripts/*.test.ts` | `npm run test:coverage`, one file: `npx vitest run <path>` | Any logic change. Extract logic from React components into pure functions in `src/lib/` so it can be tested. Coverage floors on `src/lib`, `src/config`, `src/hooks`. |
| CLI contract | `src/lib/verification/{canonical,verify,golden}.test.ts`, `src/lib/period-golden.test.ts`, `scripts/fetch-catalogs.test.ts`, with CLI-produced fixtures and goldens (`__fixtures__/`, `__fixtures__/golden/`) | `npm run test`; `npm run check:goldens` for drift from the CLI | Any change to canonicalization, signature verification, the envelope type, periods, the upload folder or the catalog types. Never edit the fixtures by hand; refresh goldens as in `docs/TESTING.md` "CLI golden fixtures". |
| Component (testing-library, jsdom) | `src/pages/*.test.tsx`, `src/hooks/*.test.ts`, first line `// @vitest-environment jsdom` | `npm run test` | A change to page state, validation messages or what a component renders for given data. |
| E2E (Playwright, Pages-like `dist`) | `e2e/*.spec.ts`, Chromium and WebKit, served by `e2e/pages-server.ts` | `npm run test:e2e` | **Required for every user-visible flow**: a new or changed route, form, download, verdict, config option or catalog behaviour gets a spec in the same commit. |
| Post-deploy smoke | `e2e/*.live.spec.ts`, run by `deploy.yml` after each deploy | `npm run test:e2e:live` (`E2E_FORM_LINKS` from `npm run collect-form-links` for the form-link spec) | A new page or flow whose absence on the live site would go unnoticed. Keep it small. |
| Node entry points | `scripts/verify-envelopes.ts`, `scripts/render-evidence-pdf.ts` and their tests | `npm run test` | Any change to them or to the `src/lib/` modules they import; the E2E repos run them from `main` and depend on their flags, input fields, output and exit codes. |

`docs/TESTING.md` has the fixture rules, the coverage floors, the Playwright conventions and the
Web Crypto and PDF specifics. The automated layers are the proof that a flow works; the browser
check below is for what a test can't judge.

## Verify in the real product

Playwright proves the flows work (see Test layers). The cmux browser check is for visual and UX
judgement a test can't make: layout, copy, spacing, focus order, how a state reads to a person.
Do it for every change that can alter what the app looks like or how it feels, at task-workflow
step 9 and again after a review fix that touches it, and to reproduce a review finding about app
behaviour. It never replaces a missing Playwright spec.

The browser is the cmux in-terminal browser. Run the setup check in
[CMUX_BROWSER.md](CMUX_BROWSER.md) first; that file also has the rules, the commands and the
browser's quirks.

1. Start the app in the background and wait until it answers:

   ```bash
   PORT=5173   # taken by another session's server? leave it running and pick a free port
   LOG="${TMPDIR:-/tmp}/spa_dev.$PORT"
   rm -f "$LOG.log"
   NO_COLOR=1 npm run dev -- --strictPort --port $PORT > "$LOG.log" 2>&1 &
   echo $! > "$LOG.pid"
   for i in $(seq 1 30); do
     grep -q "Local:" "$LOG.log" && { echo ready; break; }
     kill -0 "$(cat "$LOG.pid")" 2>/dev/null || { echo "vite exited: see $LOG.log"; break; }
     sleep 1
   done
   BASE=http://localhost:$PORT
   ```

   `npm run dev` serves the committed catalogs. `--strictPort` makes Vite exit when the port is
   taken rather than move to another one; then pick another `PORT`. Don't rely on `lsof` to find a
   free port: in a sandbox it can't see other sessions' servers. The loop waits for your Vite's own
   `Local:` line, not for the port to answer. If nothing prints after 30 seconds, read the log. For
   a change to bundling, lazy loading, routing or the base path, run `npm run build` (or the
   CLI-free build), then the same block with `npm run preview` in place of `npm run dev`; that
   serves the shipped `dist/` bundle.
2. Drive the flow the change touches:
   - **Form → PDF** (`/`, `/evidence/:framework/:evidenceId`): pick a declaration and a checklist
     entry, fill the form, submit. Confirm `evidence.pdf` downloads (`download list --json` shows
     where the browser saved it, normally `~/Downloads`; delete it when done) and the upload-path
     screen shows `{prefix}{evidence_id}/{period}/evidence.pdf` with the default prefix `manual/`.
     Open the PDF and check the header block and metadata.
   - **Verify** (`/verify`): load `src/lib/verification/__fixtures__/sample-envelope-v1.json`
     (`set-input-files --selector "input[type=file]" --file <absolute path>`). The verdict must
     show pass ("Signature valid") with no button press. Change one character inside `records` and
     confirm the verdict flips to fail. For manual-flow changes, use
     `sample-envelope-v1-manual.json`; for fan-out changes, `sample-envelope-v1-fanout.json` and
     its two `sample-envelope-v1-fanout.<vendor>.pdf` files.
3. Confirm route changes from the rendered page, not the address bar.
4. For a change near data handling, check what the page requested. After a fresh `goto` and the
   flow, this must print `[]` (no request left the app's own origin):

   ```bash
   cmux browser --surface $S eval "performance.getEntriesByType('resource').map(e => e.name).filter(n => !n.startsWith(location.origin))"
   ```

   Drop the filter to see the full list: the app's own static assets (Vite modules under
   `npm run dev`), `config.json` and `data/catalogs/*.json`.
5. Tear down: `cmux close-surface --surface $S`, then `kill "$(cat "${TMPDIR:-/tmp}/spa_dev.$PORT.pid")"`.

Code whose output no page uses (lint config, test helpers) needs no browser check; say so in the
report. A change to the build or to `scripts/fetch-catalogs.ts` is covered by the full gate
(`npm run build`, then `npm run test:e2e`, which builds and serves the Pages bundle).

## Docs routing

| Change | Agent-internal docs | Customer-facing docs |
|---|---|---|
| New or changed npm script, gate step or CI workflow | `AGENTS.md` Commands, this file ("Operations" too for a schedule or scanner) | `CONTRIBUTING.md`, `README.md` (Self-host, Develop) |
| Envelope, canonical JSON or signature verification | `docs/CONTRACTS.md`, `AGENTS.md` Contracts and Verifier limits, `docs/TESTING.md` | `SECURITY.md` ("What `/verify` proves"), `README.md` ("What a valid signature means"), `/verify` verdict copy |
| Catalog shape, evidence types, frequencies, period keys | `docs/CONTRACTS.md` | `README.md` if user-visible |
| Upload path, prefix, PDF filename, PDF layout or metadata | `docs/CONTRACTS.md`, `AGENTS.md` Conventions | `README.md` ("Use it" upload-path caveat, Self-host), upload-path screen copy |
| Runtime config or frameworks list | `docs/CONTRACTS.md` Runtime config | `README.md` (Self-host) |
| New form, page or UI flow | `AGENTS.md` Role and scope, Conventions; `docs/CONTRACTS.md` for a route or base-path change; `docs/UI.md` for a new shared piece or colour rule | In-app copy, `README.md` if it changes what users do |
| Test layout, fixtures, test tooling | `docs/TESTING.md`, this file | none |
| Dependency or toolchain change | `docs/DEPENDENCIES.md`, `AGENTS.md` Gotchas | `CONTRIBUTING.md` if setup changes |
| Scope of the SPA | `AGENTS.md` Role and scope | `README.md`, `.github/ISSUE_TEMPLATE/feature_request.md` |
| License, notices or files copied from the CLI | `AGENTS.md` Always-on rules (license) | `LICENSE`, `NOTICE`, `README.md` (License), `CONTRIBUTING.md`, the footer link |
| How users fill forms or verify envelopes | none | `sigcomply-cli` `docs/guides/manual-evidence.md` and `docs/guides/verify-evidence.md` (they own the how-to) |

A contract change also needs the matching doc change in `sigcomply-cli`.

## Repo-specific review lenses

The self-review "contracts and invariants" lens checks these against `AGENTS.md`
and `docs/CONTRACTS.md`:

- **Crypto and verification correctness**: Ed25519 through Web Crypto only (no JS crypto
  library); `canonical.ts` byte-equal to the CLI's `internal/sign`; signed bytes are exactly
  `{format_version, produced_at, records}`; large integers survive (raw text reaches
  `verifyEnvelopeSignature`); any `format_version` other than `ENVELOPE_FORMAT_VERSION` is
  refused; verdict copy claims integrity relative to the embedded key, not provenance.
- **Nothing leaves the browser**: `AGENTS.md` always-on rule "Nothing leaves the browser";
  `localStorage` stays a non-authoritative `sigcomply:*` breadcrumb.
- **PDF output contract**: upload path matches the CLI folder scheme (default prefix `manual/`, no
  framework segment, period keyed off the entry's frequency); the PDF Info `keywords` string from
  `metadataKeywords()` stays stable.
- **Catalog contract**: types in `src/types/catalog.ts` match the output of
  `sigcomply evidence catalog`; only `declaration` and `checklist` reach the browser;
  `public/config.json` stays the single framework list.
- **Scope guardrails and bundle discipline**: no form type for evidence that exists as a file;
  `@react-pdf/renderer` stays lazy-loaded; `/verify` stays button-free, dependency-free and never
  gated on a framework; `src/components/ui/` untouched by hand.

For a change to any workflow under `.github/workflows/`, check that `actionlint` and `zizmor .`
(the version pinned in `security.yml`) report no new findings on the changed file. For a change to
`deploy.yml`, also check that the deploy still fails on a `fetch-catalogs` error, that the gate steps
still run before the upload, and that only the `deploy` job holds `pages: write` and `id-token: write`.

## Commits and pushes

`AGENTS.md` "How work happens here" has the pre-launch rules: straight to `main`, no PRs, no shims.
Commit messages follow the `task-workflow` skill, with the attribution trailer your harness
provides. `main` is the live site: never push with a red gate. At public launch this changes to a PR
and review flow; revise this section and `AGENTS.md` then.

## Operations

The live site's health is the last deploy, its smoke job and what the site serves. Every command here is read-only unless it says otherwise.

### Scheduled runs

Nobody is told when a scheduled run fails except through GitHub's own email, so check them:

```bash
gh run list -R SigComply/sigcomply-evidence-spa --workflow deploy.yml --event schedule --limit 5
gh run list -R SigComply/sigcomply-evidence-spa --workflow security.yml --event schedule --limit 3
```

| Workflow | Schedule | A green run proves |
|---|---|---|
| `deploy.yml` | daily, cron 07:00 UTC | The build passed `npm audit` and every test with the Latest CLI's catalogs, the site was republished, and the smoke opened the home page, `/verify` and every form link on it |
| `security.yml` | Mondays, cron 00:00 UTC | No high or critical `npm audit` advisory, no Semgrep finding, no secret, no ZAP `FAIL` rule hit. The advisory scanners below can have findings in a green run |

GitHub starts scheduled runs late, often by many hours, and sometimes after midnight. When to
call one missing: the `ops-check` skill, step 1. GitHub disables scheduled workflows after 60 days without repo activity:
re-enable it in the Actions tab, or push.

### Check the live site

The site is https://sigcomply.github.io/sigcomply-evidence-spa/. In order of cost:

1. Read the newest `deploy.yml` run: its `smoke` job tested the live site.
2. Fetch `config.json` and `data/catalogs/soc2.json` under that URL, or open the site as "Verify in
   the real product" describes.
3. Run `npm run test:e2e:live`. The form-link spec skips without `E2E_FORM_LINKS`.

Steps 2 and 3 need network access to `sigcomply.github.io`. If your sandbox blocks it, rely on step
1 and say so.

The catalogs' own `version` field doesn't name a CLI release. To see which release the site runs,
get the `build` job's ID from the newest green deploy, then find "Installing SigComply CLI" in its
log, and compare it with the Latest release:

```bash
gh run view <run-id> -R SigComply/sigcomply-evidence-spa --json jobs --jq '.jobs[]|"\(.databaseId) \(.name) \(.conclusion)"'
gh run view -R SigComply/sigcomply-evidence-spa --job <build-job-id> --log
gh release view -R SigComply/sigcomply-cli --json tagName,publishedAt
```

A release newer than the last deploy reaches the site with the next one. To bring it sooner, run
`gh workflow run deploy.yml -R SigComply/sigcomply-evidence-spa` (this deploys).

### Alerts and scanners

```bash
gh api "repos/SigComply/sigcomply-evidence-spa/code-scanning/alerts?state=open&per_page=100" --jq '.[]|"\(.number) \(.tool.name) \(.rule.id) \(.html_url)"'
gh api "repos/SigComply/sigcomply-evidence-spa/dependabot/alerts?state=open&per_page=100" --jq '.[]|"\(.security_advisory.severity) \(.dependency.package.name) \(.security_advisory.ghsa_id)"'
gh api repos/SigComply/sigcomply-evidence-spa/security-advisories --jq '.[]|"\(.ghsa_id) \(.state) \(.severity)"'
```

The last one lists private vulnerability reports. They are confidential until fixed: keep their
details out of commits, issues and public logs.

| Scanner | Blocks | Where findings go |
|---|---|---|
| `npm audit` (high and critical) | the deploy, and the Security run | job log |
| Gitleaks | the deploy, and the Security run | job log |
| Semgrep | the Security run | job log, code scanning |
| TruffleHog | the Security run | job log |
| ZAP | its own job only; the summary job ignores it | job log |
| CodeQL, OSV, Trivy, zizmor, Scorecard | nothing (advisory) | code scanning |
| Retire.js | nothing (advisory) | the run's step summary and artifact |

Advisory findings turn nothing red, so read code scanning, not only the run result. Scorecard also
scores the project's process, such as branch protection and code review; before launch those
findings follow from pushing to `main` and need no fix.

### Dependency updates

Dependabot opens PRs every Monday. They are a list of what is waiting, not something to merge: make
the updates in one batch on `main`, as `docs/DEPENDENCIES.md` "Update dependencies" says, including
the Playwright image step. A high or critical npm advisory blocks every deploy until it is fixed, so
handle it before other updates.

### When a deploy is red

A failure in `build` or `e2e` leaves the previous site up, but new CLI catalogs don't reach it. A
failure in `smoke` means the site is already live and broken. Causes that need no commit here:

- A new high or critical advisory makes `npm audit` fail the `build` job.
- A new CLI release whose failed `check` exits with anything but 1, or prints no form link for a
  framework, fails `collect-form-links` in `build`.
- A release whose form links don't open a form fails `smoke`. The cause is usually the CLI's
  `FormURL` or a route change here.
- A release whose catalogs don't match `src/types/catalog.ts`, or that can't serve a framework in
  `public/config.json`, fails `npm run build`.

A red `ci.yml` doesn't stop the deploy of the same commit, so a commit can be live with CI red. Fix
CI anyway, before the next task.

### Roll back

A red deploy or a broken site comes before other work. Fix forward when the fix is small and clear.
Otherwise revert:

1. Check that the site broke with a commit here: the last good deploy used the same CLI release. If
   the release changed and the commit didn't, reverting here won't help.
2. For a commit here, run `git revert <sha>`, then the gate, then push. If the commit was one side
   of a CLI contract, agree the order with the CLI side first (`cross-repo-testing` skill).
3. For a CLI release, the fix is a new CLI release, then a deploy here. Every deploy resolves the
   Latest release, so re-running an old deploy brings the same release back. Changing which release
   is Latest affects every CLI user: ask the human.
4. Watch the deploy through `smoke`.

`npm audit` runs in every deploy, so an advisory blocks a revert too. Fix the advisory first.

### Bundle size

For a performance check, or a change to dependencies or imports, compare the `dist/assets` sizes that
`npm run build` prints before and after the change. There is no size budget in CI: report the two
numbers and explain an increase.

- `index-*.js` is what every visitor downloads.
- `render-*.js` is the PDF renderer. It must stay a separate file, loaded on submit. No test checks
  that, so look for it in the output.

## Debugging

There is no server, no log store and no error tracker. Errors show up in three places:

- **Unit-level bugs** (canonicalization, period math, upload path, metadata strings): reproduce as
  a failing `*.test.ts` case first. `/verify` failures on a valid envelope usually mean
  canonicalization drift: compare `canonicalJSON()` output with the CLI reference fixture.
- **UI and runtime bugs**: reproduce with `npm run dev` and read the browser console. A render
  error shows the `ErrorBoundary` fallback instead of a blank page; the stack is in the console.
- **Deploy failures**: `gh run view <run-id> --log-failed`. Reproduce with `npm run build` and the
  CLI on `PATH`; without the CLI, `npx tsc -b && npx vite build` covers everything but the catalog
  refresh. Reproduce a `collect-form-links` failure with
  `npm run collect-form-links -- --out "${TMPDIR:-/tmp}/form-links.json"` (CLI on `PATH`), and a
  `smoke` failure with `E2E_FORM_LINKS="${TMPDIR:-/tmp}/form-links.json" npm run test:e2e:live`.
