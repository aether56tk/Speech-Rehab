# Security and privacy

## Current status

Speech-Rehab is a prototype management application. It includes browser-side Supabase authentication, a per-account cloud workspace, a separate clinic workspace, and a browser-local cache. The presence of authentication and row-level security (RLS) code is not proof that the deployed database is correctly configured or secure.

**Do not enter real patient, child, or other identifiable clinical information.** Use fictional data while developing and testing.

## Data locations and boundaries

- The personal workspace is cached in browser `localStorage` and synchronised to the Supabase `user_workspaces` table after sign-in.
- The clinic workspace uses Supabase tables and role-oriented UI flows for clinic owners, therapists, student clinicians, and parents.
- Browser local storage is accessible to anyone who can use that browser profile.
- JSON backups and CSV exports are ordinary files and are not encrypted by this application.
- The Supabase publishable key in the browser is designed to be public. It is not an authorization boundary; database grants and RLS must enforce access.
- Never place a Supabase service-role key, database password, signing secret, or other privileged credential in browser code or this repository.

## Critical migration warning

The currently committed `supabase/setup.sql` has source-level defects, including malformed function-body delimiters, an invalid JavaScript-style comment, duplicated/interleaved RPC definitions, and references to clinic tables not created by the inspected file.

**Do not apply this file to a live Supabase project.** Reconstruct versioned migrations from the actual deployed schema and validate them in a disposable project first. See [AUDIT_REPORT.md](AUDIT_REPORT.md).

## Minimum requirements before real clinical use

- Verify RLS is enabled on every exposed table and test all roles with separate accounts.
- Enforce client-level access in database policies, not only in the UI.
- Test that parents can access only records explicitly shared with them.
- Test cross-clinic isolation and revoked/expired invitation behavior.
- Define consent and authorization for child/family information.
- Minimize data and prefer coded identifiers where appropriate.
- Define retention, correction, export, deletion and account-closure procedures.
- Protect backups and avoid shared/public devices for sensitive data.
- Add auditable access and change history for consequential clinical records.
- Review applicable institutional, legal, clinical and security requirements.

## Import and export

Backup JSON is untrusted input. The application validates and normalizes some fields, but the import path still needs comprehensive size, schema, relationship and malicious-input testing. CSV exports must be reviewed before opening in spreadsheet software; formula-like values are neutralized in the current branch.

## Reporting

Do not publish credentials, exploitable details, participant information or clinical records in public issues. Use GitHub private vulnerability reporting if enabled, otherwise contact the maintainer privately through the GitHub profile.

## Evidence boundary

This document is a source-based security note, not a penetration test, database audit, privacy certification, regulatory compliance statement, or clinical safety approval.
