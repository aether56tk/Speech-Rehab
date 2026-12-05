# Engineering plan

## Current architecture (source inspected)

- Browser-first HTML, CSS and JavaScript application.
- Supabase JS client loaded from a pinned CDN version.
- Supabase Auth email/password sign-up and sign-in.
- Personal workspace stored in the browser cache and synchronised to `user_workspaces`.
- Separate clinic workspace UI in `clinic.js`, using Supabase tables and RPC functions.
- Static shell/offline caching through `sw.js`.
- JSON backup/restore and CSV response export.
- Android Gradle/Compose project files are present, but the inspected README describes the browser app as the primary usable workflow. Do not infer that the Android application is complete from build files alone.

## Current constraints and risks

- The committed Supabase setup SQL is malformed and incomplete. Do not apply it to a live project.
- Source-level RLS policies do not prove deployed RLS configuration or role isolation.
- Browser localStorage is accessible to users of the same browser profile.
- JSON backups and CSV exports are not encrypted by this application.
- Backup import needs stricter schema, size, relationship and round-trip tests.
- Browser UI and database role flows have not been verified with real end-to-end tests in this audit.
- Auth/session loading and debounced sync need account-switching and network-failure tests.
- The existing smoke script performs JavaScript parsing and static source-marker checks; it is not a browser or security test.

## Engineering priorities

1. **Database recovery:** inspect the actual Supabase schema and migration history; replace the broken setup script with ordered, versioned migrations.
2. **Authorization verification:** test owner, therapist, student-clinician and parent permissions using separate test accounts and negative access cases.
3. **Input boundaries:** enforce strict import schema, file-size limits, stable IDs, referential integrity and explicit restore preview.
4. **Browser QA:** add Playwright or equivalent tests for auth, CRUD, planning, responses, diary, CSV, backup round-trip, offline behavior and account switching.
5. **XSS and output safety:** escape all dynamic HTML attributes/text and neutralize spreadsheet formula prefixes in CSV.
6. **Reliability:** test stale auth responses, sync races, retries, network loss and sign-out during pending writes.
7. **Maintainability:** split the large inline application into modules only after behavior is covered by tests.
8. **Clinical governance:** define consent, retention, correction, deletion, audit history and institutional review before any real clinical use.

## Data entities

- Personal client, activity/task, response and diary records are stored in the workspace JSON.
- Clinic clients, memberships, invitations, client access grants and clinical records are intended to be separate database entities.
- The actual deployed database schema must be inspected before changing or regenerating those structures.

## Non-functional requirements

- Keep secrets out of the browser and repository.
- Treat all imported JSON, user text and remote records as untrusted.
- Enforce authorization on the server.
- Never infer clinical accuracy or improvement from software functionality.
- Preserve a reliable backup/export path and clearly communicate its privacy limitations.
- Make errors actionable without exposing secrets or sensitive data.
- Record test evidence accurately; source inspection is not runtime verification.
