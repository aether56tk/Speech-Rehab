# Speech-Rehab source audit

**Audit branch:** `audit/speech-rehab-hardening`  
**Baseline:** `main` at `c3c70a2ec7407ca0938ede76cfc35bd7d980d256`  
**Scope:** source and repository configuration review plus read-only Supabase project discovery. No database queries or modifications were performed. The linked Supabase project metadata reports status `INACTIVE`, so its deployed schema could not be inspected.

## Executive summary

The repository has a useful browser-based therapy-planning workflow and a separate Supabase clinic workspace. However, the database setup script is not safe to apply, and the current QA checks do not exercise the application's real workflows. Treat this as a prototype; do not enter real patient or child records until the database, access controls, backup handling and operational safeguards have been independently verified.

## Findings

### Critical — Supabase setup script is malformed and incomplete

File: `supabase/setup.sql`

Observed in the committed source:
- A JavaScript-style `//` comment appears in SQL.
- Multiple PL/pgSQL function bodies begin with `as $` and end with `$;` rather than a valid dollar-quoted body delimiter.
- A function definition is interrupted by public RPC wrapper definitions before the original body is complete.
- RPC wrappers are duplicated.
- The file references clinic tables (`clinics`, `clinic_memberships`, `clinic_invitations`, `clinic_clients`, `client_access`, `clinical_records`) but does not create those tables in the inspected migration.
- Policies and indexes therefore depend on schema objects that are not provisioned by this file.

**Impact:** a fresh database setup is expected to fail; existing deployments may be in an unknown partial state. This audit did not execute SQL against Supabase.

**Required next step:** reconstruct a versioned migration from the actual deployed schema and intended role model, then validate it against a disposable Supabase project before considering production use. Do not run this file against a live project.

### High — clinic access model needs end-to-end verification

Files: `clinic.js`, `supabase/setup.sql`

The UI distinguishes owner, therapist, student-clinician and parent roles, and uses RPCs for invitation creation/acceptance. Source inspection alone cannot establish that every table has RLS enabled, that grants are least-privilege, or that a parent can read only explicitly shared client records. The migration defects above prevent confidence in the intended policies.

**Required next step:** test positive and negative access cases using separate test accounts for every role, including cross-clinic and unshared-client access.

### High — backup import is a trust boundary

File: `index.html`

Backup JSON is untrusted input. Record identifiers were interpolated into HTML attributes without escaping in several client/task render paths. This branch escapes those identifiers before inserting them into HTML attributes. The import workflow still needs deeper schema, size, relationship and round-trip tests.

### Medium — CSV formula injection and line endings

File: `index.html`

CSV fields were quoted but not neutralized when a value began with a spreadsheet formula marker. Quoting alone does not prevent spreadsheet formula execution. The export path now prefixes potentially executable values and emits actual CRLF row separators.

### Medium — documentation disagrees with implementation

Files: `README.md`, `SECURITY.md`, `ENGINEERING.md`

The README describes Supabase authentication, cloud workspace sync and clinic workspaces. The security and engineering documents still describe a local-only application without accounts or server authorization. Documentation is being reconciled to the inspected implementation and its limitations.

### Medium — current smoke test is mostly static source inspection

Files: `scripts/smoke-check.mjs`, `.github/workflows/smoke.yml`

The existing smoke script parses JavaScript and checks for source markers. It does not run a browser, verify database policies, exercise authentication, test backup restoration, or test role isolation. Passing it must not be described as end-to-end or security validation.

### Medium — cloud sync and auth lifecycle require race/failure testing

File: `index.html`

The auth state listener and initial session lookup can both call the asynchronous workspace loader. Debounced workspace writes and account changes also need tests for stale responses, switching accounts, network failures and unsaved changes. No race condition was reproduced in a browser during this source-only audit.

### Low — release workflow documentation is stale

File: `README.md`

The README refers to a Pages workflow, but the inspected `.github/workflows` directory contains only `smoke.yml`. Deployment configuration must be checked in repository Settings and the actual Pages deployment history.

## Changes made on this branch

- Escaped imported client/task IDs at HTML attribute insertion points.
- Added CSV formula-prefix neutralization.
- Corrected CSV row separators to CRLF.
- Added this audit report.
- Updated security, engineering and QA documentation to reflect the actual source and evidence limits.
- Updated the smoke script to assert the new security-sensitive output paths are present.

## Verification status

- Source inspected: yes.
- Supabase project discovery: linked project `ClinicCraft` reported `INACTIVE`.\n- Database schema/migrations queried: no (project inactive).\n- SQL executed against Supabase: no.
- Browser end-to-end tests: not run.
- Role-isolation tests: not run.
- GitHub Actions run on this branch: not yet observed.
- Clinical validation: not established.

## Recommended next phases

1. Recover the actual deployed Supabase schema and replace the broken setup file with ordered, versioned migrations.
2. Test RLS and RPC permissions using isolated test users for owner, therapist, student clinician and parent.
3. Add real browser tests for authentication, client CRUD, session records, backup import/export, offline behavior and account switching.
4. Add import size limits, strict field validation, referential-integrity checks and backup restore previews.
5. Review all HTML insertion paths and dependency loading / CSP strategy.
6. Define consent, retention, deletion, audit logging, backup protection and incident response before any real clinical deployment.

## Clinical and privacy boundary

Speech-Rehab is a management and documentation prototype, not an assessment or diagnostic instrument and not an autonomous treatment system. Use fictional data during development. Do not store identifiable patient or child data in the public demo or until institutional, legal, security and clinical governance requirements have been met.
