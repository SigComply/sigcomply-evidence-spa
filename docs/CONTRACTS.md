# Contracts with sigcomply-cli

What this app shares with the CLI, file by file, and what `/verify` may show and claim. The rules
that apply to every task are in `AGENTS.md` ("Contracts with sigcomply-cli", "Verifier limits").
Change a contract only together with the matching `sigcomply-cli` change.

## Where each side lives

| What | This repo | CLI side |
|---|---|---|
| Catalog JSON | `src/types/catalog.ts` (`Catalog`, `CatalogEntry`) | `internal/manualcatalog/catalog.go` (`Catalog`, `Entry`), output of `sigcomply evidence catalog --framework <fw> -o json` |
| Catalog `type` | `declaration` \| `checklist` \| `document_upload`; `fetch-catalogs` keeps only the first two | `manualcatalog.EvidenceType` |
| Catalog `frequency` | `daily` \| `weekly` \| `monthly` \| `quarterly` \| `yearly` | CLI cadence `annual` exports as `yearly` (`manualcatalog.FrequencyYearly`) |
| Upload folder | `computeUploadPath` in `src/lib/storage-path.ts`: `{prefix}{evidence_id}/{period}/evidence.pdf`, no framework segment | `FolderPrefix` in `internal/sources/manual/paths.go` |
| Default prefix | `storage.prefix` `manual/` in `public/config.json` and `DEFAULT_CONFIG` in `src/config/runtime.ts` | `defaultPrefix` in `internal/sources/manual/factory.go` |
| File name | `evidence.pdf` is a suggestion only | The CLI reads every supported file in the folder |
| Period key | `src/lib/period.ts`: `2026`, `2026-Q1`, `2026-03`, `2026-W14`, `2026-04-18`, from the entry's frequency | `planner.CadencePeriod` (`internal/planner/period.go`) |
| Envelope | `src/types/envelope.ts` (`format_version`, `produced_at`, `records`, `signature`) | `internal/core/envelope.go` |
| Manual record payload | `ManualDocumentPayload` and `ManualInstancePayload` in `src/types/envelope.ts` | `manualManifest` and `instanceManifest` in `internal/sources/manual/manual.go` |
| Canonical JSON | `src/lib/verification/canonical.ts` | `internal/sign/canonical.go`; byte-equal |
| Signature | Ed25519 via Web Crypto, base64 32-byte key and 64-byte signature | `internal/sign` |
| Run manifest | `verifyManifest` in `scripts/verify-envelopes.ts`: `run.v1`, signed object = manifest minus `signature`, `file_hashes` keyed by run-relative path, values `sha256:<hex>` | `internal/core/manifest.go`, `internal/sign/manifest.go`, `writeManifest` in `internal/orchestrator/orchestrator.go` |
| Form deep link | Route `/evidence/:framework/:evidenceId` in `src/App.tsx`, under the Pages base path | `manualcatalog.FormURL` and `DefaultFormBaseURL` in `internal/manualcatalog/formlink.go` |

`docs/TESTING.md` "CLI golden fixtures" says which golden pins which contract and how to refresh
them.

## Form deep link

The route renders every `declaration` and `checklist` entry. An unknown ID shows a "not found" page
that links back. `check` and `evidence due` print the link for failing or due `declaration` and
`checklist` entries only. The smoke finds the links by the CLI's `↳ fill in the form:` output line
(`scripts/collect-form-links.ts`), so that line's wording is part of the contract.

A route or base-path change here breaks both checks on it:

- The GitHub E2E release gate asserts that every link a CLI candidate prints is exactly
  `https://sigcomply.github.io/sigcomply-evidence-spa/evidence/<framework>/<id>` for a
  `declaration` or `checklist` entry.
- After each deploy, the smoke opens every link the Latest release prints
  (`scripts/collect-form-links.ts`, `e2e/form-links.live.spec.ts`).

## CLI release download

`deploy.yml` downloads the latest CLI release and accepts only build provenance signed by the CLI's
`auto-release-pipeline.yml` or `release.yml` workflow. Renaming either one in the CLI repo breaks the
deploy.

## Catalog validation

`fetch-catalogs` checks the CLI output against `src/types/catalog.ts` with
`src/lib/catalog-validate.ts`. The app runs the same validator on every catalog it loads.

- These fail the build: an unknown `type`; a bad `version` or `entries`; a `framework` that is bad
  or isn't the one requested.
- These fail the build on the entries the app renders (`declaration`, `checklist`): an unknown
  field, a missing required field, a wrong type, an unknown enum value, a duplicate `id`, and an
  entry or item `id` that isn't one safe path segment (`ID_PATTERN`:
  `^[A-Za-z0-9][A-Za-z0-9._-]*$`).
- These only print a warning, because the app never ships them: unknown top-level fields, and
  unknown fields on a dropped `document_upload` entry. Nothing else on such an entry is checked
  except its `type`.
- When the Go struct changes, update the types and the validator together (JSON tags and
  `omitempty` against optional `?`).

## Upload prefix

The shown prefix comes from this deployment's `config.json`. It must equal the `prefix` of the
project's `manual.pdf` source. Both sides collapse trailing slashes to one and add one when missing
(`folders` in the periods golden).

## Runtime config

`public/config.json` holds `frameworks` and `storage` (`show_upload_path`, `prefix`).

- A framework name must match `FRAMEWORK_PATTERN` (`^[a-z0-9][a-z0-9_-]*$`); `loadConfig` drops any
  other. `fetch-catalogs` reads the list with `frameworksFromConfig()`, and a framework the released
  CLI can't serve fails the build.
- To add a framework, add it to `public/config.json`, then run `npm run fetch-catalogs`.
- `loadConfig()` fetches the file relative to `import.meta.env.BASE_URL` and falls back field by
  field to `DEFAULT_CONFIG`.
- Self-hosted copies can replace `config.json` without a rebuild. The public site ships the
  committed file.

## What `/verify` shows

`SECURITY.md` "What `/verify` proves" is the public statement of these limits. Keep it, the UI copy
and this section in step.

- The valid verdict calls the file "self-consistent" and shows the key's SHA-256 fingerprint
  (`keyFingerprint` in `src/lib/verification/verify.ts`). `VerdictBanner copy` in
  `src/pages/Verify.test.tsx` and its mirror in `e2e/verify.spec.ts` enforce the banned words.
- A single-folder manual record shows its signed verdict fields (`recordedChecks` in
  `src/lib/verification/manual.ts`; a check the CLI never ran reads "not checked").
- These appear only once the signature is valid: the recorded verdicts, fan-out members included;
  the PDF check; the evidence ID and period badges; the folder URI and expected hash in "Envelope
  details". Until then the raw records block, labelled "Unverified file contents", is the only place
  payload values appear (`Verify page with an invalid signature` in `src/pages/Verify.test.tsx`).
- `parseEnvelopeText` refuses a `signed_document` payload whose known fields have the wrong type, or
  that lacks a boolean the CLI always writes, so the page never renders one (`manualPayloadProblem`
  in `src/types/envelope.ts`). Those booleans are `file_present`, `in_temporal_window` and
  `file_valid` on a record with `evidence_id`, and those plus `required` and `satisfied` on every
  member.
- `file_hash` is the hash of the merged PDF, which the CLI stores in the run folder as
  `policies/<policy_id>/attachments/<evidence_id>.pdf` (fan-out: `<evidence_id>.<member_id>.pdf`).
  It equals the uploaded file only when the folder held one PDF.
- Fan-out envelopes (one folder per vendor) carry per-member verdicts and hashes under `instances`
  (`ManualInstancePayload`), and no top-level `file_hash`. `/verify` shows the signed verdicts and
  matches a dropped PDF against any member's `file_hash` (`src/lib/verification/manual.ts`). It
  displays the verdicts; it never re-derives them.
- `/verify` checks one envelope at a time and never reads a run's `manifest.json`.
  `npm run verify-envelopes` does check the manifest and its `file_hashes`.
