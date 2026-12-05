# Speech Rehab Management

Speech Rehab is a browser-first, mobile-friendly management workspace for speech-language rehabilitation. It is intended to help clinicians, student clinicians, and eventually parents organize therapy goals, activities, sessions, responses, notes, and home practice.

## Live prototype
If GitHub Pages is enabled: https://aether56tk.github.io/Speech-Rehab/

## Current features
- Dashboard for client and activity overview
- Client profiles: create, edit, search, and delete
- Goal library with example targets, techniques, and activities
- Session activity planning and completion tracking
- Response recording: response type, prompt level, optional trial count and notes
- Therapy diary notes and response history
- JSON backup export and restore
- CSV export of response records
- Responsive layout and basic PWA/offline shell
- Supabase email/password sign-up and sign-in
- Private per-account cloud workspace with RLS
- Clinic creation, role-based invitations for therapists/student clinicians/parents, and single-use invitation tokens
- Clinic client records and therapy notes with explicit parent read-sharing
- Clinic database policy and RPC draft in `supabase/setup.sql` (currently defective; do not apply to a live project)
- Per-account cloud workspace sync with row-level security (RLS)
- Profile creation on sign-up and a private workspace row per account
- Cloud sync status and sign-out

## Run without Android Studio
Open the GitHub Pages URL in a browser. For local testing, serve the repository root through any static HTTP server. The app source includes Supabase Auth, a per-account `user_workspaces` record, a browser-local cache, and a separate clinic workspace. The browser key is a publishable key, not a secret; database grants and RLS must enforce access. The current SQL setup script contains defects identified in [AUDIT_REPORT.md](AUDIT_REPORT.md) and must not be applied to a live project. Use fictional data only until the schema and role permissions have been verified.

## Product boundary
This is a rehabilitation management prototype, not an assessment, diagnostic, or autonomous treatment system. Goal/technique/activity recommendations are examples; a qualified clinician must review and individualize them. Use fictional data only until your clinic's privacy requirements and operational controls are reviewed. The source includes a separate clinic workspace module and role-oriented UI flows. The intended database model includes clinic memberships and per-client parent read access, but the current SQL setup is defective and deployed authorization has not been verified. Invitation tokens are generated in-app and must be shared manually with the invited email. The personal workspace and clinic records are separate in the UI; existing personal records are not automatically migrated into clinic records. Do not infer that role isolation is secure until database migrations and negative access tests pass. This prototype is not a substitute for a full clinical-record compliance review.

## Quality process
This project uses a small, inspectable workflow inspired by gstack's separation of product planning, design review, engineering review, QA, and security review. It does not install or copy gstack runtime code.
- [Product brief](PRODUCT.md)
- [Design system](DESIGN.md)
- [Architecture and engineering plan](ENGINEERING.md)
- [Security and privacy notes](SECURITY.md)
- [QA plan](QA.md)
- [Security audit report](AUDIT_REPORT.md)
- [Changelog](CHANGELOG.md)

## Publishing

The inspected repository currently contains a smoke-check workflow at `.github/workflows/smoke.yml`; it does not contain a Pages deployment workflow. Configure GitHub Pages under **Settings → Pages** and verify the deployment history and live URL before describing the site as deployed.

## Next milestones
1. Add stable multi-record session templates and editing.
2. Add a restore/import preview and clear merge/replace options.
3. Split the prototype into maintainable modules and add automated browser tests.
4. Add clinic workspaces with explicit therapist/student/parent membership and client-level permissions.
5. Add automated browser tests, recovery flows, and a privacy/security review before real patient use.
