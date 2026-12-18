# Development handoff

2026-12-18 · issue #3 resolved on main · alpha.2 remains the published version.

1. Read CURRENT, VALIDATION and docs/RELEASE; check clean Git state and remote main.
2. Published version is 0.1.0-alpha.2 at 291c8cca0264ed341089af39001d52469e4dd1c9.
   Do not repeat the upload or alter its immutable tag. GitHub prerelease, registry
   checksum/VCS identity, docs.rs and fresh registry consumers are verified.
3. Both Cargo lockfiles were refreshed together at `4275867`. Check each with
   `cargo audit --file <lockfile> --deny warnings` on future dependency changes.
   PR #9 resolved issue #3 at `c5a1f2f`. For table regeneration, follow
   [the development guide](../docs/DEVELOPMENT.md#reference-fixtures).
   Select the next product issue or address the governance follow-ups. Main protection
   and trusted-publishing files remain proposals; release authorization did not
   invent account/legal sign-offs. The older alpha.1 GitHub draft is preserved.
4. New release work needs a new version and release direction. Hosted model calls
   require separately scoped inputs, model and call/cost limits.
5. Close subsequent work with appropriate checks, status/history reconciliation,
   commit/push and the active-project registry clean/pushed check.

Release logs/receipts remain ignored under target/release-alpha2. No live-model
calls or additional service setup were part of this release.
