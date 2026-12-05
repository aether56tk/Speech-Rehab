# QA plan

## Current automated check

`node scripts/smoke-check.mjs` parses the inline application JavaScript and clinic JavaScript, then checks for selected source markers. This is a **static smoke check**, not a browser end-to-end test, database test, penetration test or clinical validation.

## Required browser checks

- [ ] Root page loads and all navigation sections work.
- [ ] Sign-up, email confirmation, sign-in, sign-out and password recovery behave correctly.
- [ ] Switching accounts never displays or overwrites another account's workspace.
- [ ] Add, edit, search and delete a fictional client.
- [ ] Deleting a client removes linked tasks, responses and diary notes after confirmation.
- [ ] Add activities, mark completion and record responses.
- [ ] Add, edit and delete diary notes.
- [ ] Export and restore a backup; verify record counts and relationships.
- [ ] Reject oversized, malformed and malicious backup files without changing current data.
- [ ] CSV exports preserve commas, quotes and CRLF rows and neutralize spreadsheet formula prefixes.
- [ ] Test mobile width, keyboard navigation and screen-reader labels.
- [ ] Test offline shell behavior and recovery after reconnecting.

## Required database authorization checks

Run only against a disposable test project with fictional data and separate accounts.

- [ ] User A cannot read or modify User B's personal workspace.
- [ ] Clinic owner can manage only clinics they own.
- [ ] Therapist and student clinician access is limited to active memberships and permitted client records.
- [ ] Parent can read only explicitly shared client records.
- [ ] Parent cannot create, update or delete clinical records.
- [ ] Cross-clinic access is denied.
- [ ] Expired, reused, wrong-email and revoked invitations are denied.
- [ ] Revoked membership/access immediately removes access.
- [ ] Unauthenticated and anonymous roles cannot call privileged RPCs or read protected tables.

## Evidence levels

- Static source inspection proves only that source patterns exist.
- Automated script tests prove only the code paths they actually execute.
- Browser automation is required to claim user workflows were exercised.
- Database authorization tests are required to claim RLS/role isolation was checked.
- Deployment is confirmed only from GitHub Pages settings, deployment history and a live-page check.
- Clinical validity requires an appropriately governed research protocol and reference data; software tests do not establish it.

## Test data

Use clearly fictional records such as “Demo Client A”. Never place identifiable patient details, recordings or consent documents in public examples, screenshots, issues or test fixtures.
