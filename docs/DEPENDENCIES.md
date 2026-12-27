# Dependencies and supply chain

How npm packages, GitHub Actions and CI tools are pinned here, and how to update them. The age rule
for security fixes is in the `review-security` skill
(`.claude/skills/review-security/SKILL.md`, "Dependencies").

## npm controls

`package.json` `engines` sets the Node and npm floors, and `.npmrc` `engine-strict` enforces them:
`npm ci` on an older version fails with `EBADENGINE` or `notsup`. npm older than the floor ignores
some of the keys below without a warning or has gaps in enforcing `allowScripts`, so never lower
it. Run npm on the `.nvmrc` Node: `mise exec node@$(cat .nvmrc) -- npm ...`.

- **Age gate.** `.npmrc` `min-release-age` makes npm refuse a version published less than 7 days
  ago (`ETARGET ... with a date before ...`). Dependabot's `cooldown` waits as long (longer for
  majors), so its version-update PRs don't propose a
  version npm refuses. A security PR may: see the next bullet.
- **Skipping the age gate.** Only a fix for a published advisory may skip it, under the age rule in
  the `review-security` skill:
  `npm install --min-release-age-exclude=<pkg> <pkg>@<version>`. That exempts one package for one
  command; never set the release age to zero. For a transitive package use `npm update` with the
  same flag, or an `overrides` entry (`npm install` would add it to `package.json`). Check the
  lockfile diff and name the advisory in the commit.
- **Sources.** `allow-git=none` and `allow-remote=none` refuse git and URL dependencies.
- **Install scripts.** `strict-allow-scripts=true` fails the install when a dependency has an
  install script that `allowScripts` in `package.json` doesn't list. `esbuild` and `fsevents` are
  denied (`false`): esbuild's binary comes from its `@esbuild/<platform>` package, so the
  postinstall isn't needed. List packages waiting for a decision with
  `npm approve-scripts --allow-scripts-pending`. Deny one with `npm deny-scripts <pkg>`. Ask the
  human before you approve one with `npm approve-scripts <pkg>` (writes a pinned `pkg@version`
  entry). Don't add `ignore-scripts` to `.npmrc`: it breaks
  `approve-scripts`. Re-check these keys when npm 12 changes the install-script defaults.

## Pinned CI tools

- GitHub Actions: pinned to a commit SHA with the version in a comment.
- Container images, by digest: Playwright (`ci.yml`, `deploy.yml`), Semgrep and ZAP
  (`security.yml`).
- Downloaded binaries, by sha256: Gitleaks, Vale, actionlint.
- Trivy, Syft and zizmor: a version input on their actions.

Dependabot updates the npm packages and the actions, not the images, binaries or version inputs.

## Update dependencies

1. List what is waiting: `gh pr list -R SigComply/sigcomply-evidence-spa --author app/dependabot`.
2. Don't merge those PRs. Make the same updates on `main`: `npm install <pkg>@<version>` for a
   direct dependency, `npm update <pkg>` for a transitive one, and the PR's SHA and version comment
   for an action.
3. If `@playwright/test` moved, do the Playwright image step below in the same commit.
4. Read the changelog of each package that ships in the bundle, and the whole lockfile diff. An
   unexpected package, install script or source is a stop-and-ask.
5. Run the gate (`docs/WORKFLOW.md` "Gate") and `npm audit --audit-level=high`, then commit and push.
6. Dependabot closes its npm PRs once `main` has the version. Close any that stay open, naming the
   commit that has the update.

### Images, binaries and version inputs

Dependabot doesn't propose these, so check each one in "Pinned CI tools" when you do a round of
updates or a scanner reports it:

1. Take a release that is at least 7 days old, under the same age rule as npm packages.
2. Take the sha256 from the release's checksum file, or the image digest from the registry with
   `docker buildx imagetools inspect <image>:<version>`.
3. Change the version and the hash together, in every workflow that pins the tool:
   `grep -rn '<tool>' .github/`. Gitleaks is in both `deploy.yml` and `security.yml`.

### Playwright image

`ci.yml` (`test`) and `deploy.yml` (`e2e`, `smoke`) run in `mcr.microsoft.com/playwright`. Its tag
must equal the `@playwright/test` version in `package-lock.json`. A mismatch doesn't fail CI: a
step downloads the missing browsers instead. So compare them yourself:

```bash
grep -A1 '"node_modules/@playwright/test"' package-lock.json
grep -n 'playwright:v' .github/workflows/ci.yml .github/workflows/deploy.yml
```

Set the new tag and its digest in all three places. Get the digest from the registry with
`docker buildx imagetools inspect mcr.microsoft.com/playwright:v<version>-noble`. If you can't reach
the registry or run Docker, ask the human for it. Never guess a digest or drop the pin.
