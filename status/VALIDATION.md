# Validation evidence

## Issue #3 — 2026-12-18

The [merge commit](https://github.com/jasonduncan/semantic-operators-rs/commit/c5a1f2f8f514d1053afb2a55f5b1c8c2c2354803)
has the same Git tree as the approved PR head `b685fc9`. All 11 checks passed,
including [platform and packaging CI](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50372554687),
[dependency policy](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50372554660)
and [secret scanning](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50372554758).

- The Python 0.12.0 reference at `07fb1f3` and CPython 3.13.13 reproduced
  the fixture file and Unicode 15.1 table byte-for-byte. The formatter matched
  Python on all 1,112,064 Unicode scalars and 4,913 mixed strings.
- Local locked checks passed 12 core and wire tests, 88 all-feature tests,
  and both downstream builds with an isolated cache of locked crates.
- The documentation follow-up passed the focused tests and package checks.
  In an isolated copy, the documented procedure preserved the table after
  the Python 3.12 version check failed and regenerated it exactly on 3.13.
  The packaged notice links to the verified generator at the merge commit.

## Dependency maintenance — 2026-12-18

Verified source `4275867bb464d785bf2196789549ec9d6e5dfb26` includes the
original commits from #1 and #4 and a paired refresh of the library and
triage app lockfiles. It changes no Rust source or reference fixture.

- Local macOS arm64, Rust 1.100.0, locked builds. Formatting, strict Clippy
  for the library and app, 54 default tests, 88 all-feature tests, four
  doctests, strict rustdoc and fixture provenance passed. The standalone
  app passed 32 localhost scenarios and the Python tooling passed 19 tests.
- cargo-audit 0.22.2 with warnings denied checked 137 dependencies per lock
  against [RustSec d1dd20e](https://github.com/RustSec/advisory-db/commit/d1dd20eee77ca1ca60ed63d7bc9c0d1db691e284).
  Each reported zero matching advisories and zero warnings, down from six
  advisory matches and four yanked package warnings per lock on `8baa485`.
  No ignores were added. This result is specific to that database snapshot.
- The archive check passed for default and optional-feature consumers. The
  default graph retains runtime and transport isolation. The locked all-feature
  publication dry run passed. No upload or hosted model call occurred.
- [CI 50364613113](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50364613113)
  passed on stable and 1.85.0 across Linux, macOS and Windows, including the
  feature, packaging and documentation jobs.
- [Dependency checks 50364613174](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50364613174)
  passed for both lockfiles, license policies, sources, bans and unused dependencies.
  [Secret scan 50364612979](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/50364612979)
  passed on the same source.

## M7 standalone consumer — 2026-10-17

The library source, frozen tests and Cargo package are unchanged. Added an
independent JSONL triage application, its Cargo.lock, a subprocess/HTTP harness,
and consumer checks to every OS/toolchain CI job.

- Stable and Rust 1.85 consumer builds/Clippy with warnings denied passed locally.
- 32 JSONL/HTTP scenarios passed on the Rust 1.85 binary, including decided and
  review outcomes, exact threshold equality, normalized evidence, reported call
  metadata, call count, partial output on fatal errors, preflight rejection and
  input size/budget boundaries. Windows runs 31 scenarios, excluding the Unix-only invalid-argv check.
- The initial local socket bind was denied by the sandbox. The approved localhost
  rerun passed. Tests use synthetic responses and a fixed fake credential, with
  inherited proxy settings removed. No hosted model calls.
- Independent review found a non-UTF8 argv panic; generic fallible argument parsing
  now gives exit 2. The app's remote opt-in is a configuration guard, not a network
  sandbox; its inherited proxy behavior is documented.
- Documentation links/provenance and formatting pass. Cargo package --list still
  contains 31 files, excluding the integration application and private status.
- Hosted consumer CI passed as recorded below. Prior alpha CI on the exact
  previous handoff commit c8a64d7 passed all eight jobs in
  [run 39068393148](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39068393148).


### M7 hosted receipt

[Run 39074395130](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39074395130)
passed all eight jobs at feb00f2ae3d58f9b75b4c98ef8e2a21aa1a5995c.
Each Linux/macOS/Windows stable/MSRV job now also formats, lints, builds and runs
the standalone consumer through its local HTTP harness. Unix runs 32 scenarios;
Windows runs 31, omitting the non-UTF8 Unix argv case. Existing library suites,
feature matrix and packaged consumers remain green.

Final closing edits only update handoff/status; app, harness, locks, library and
workflow match the passing commit. Local docs/manifest checks are repeated after
closing. No live provider/model evidence is implied by this test receipt.

## Implementation candidate — 2026-10-17

0.1.0-alpha.1, macOS aarch64. Rust 1.98.1 and Rust 1.85.0 minimum toolchain.
These checks exercise implemented library behavior; they do not qualify model quality.

| Check | Observed result |
|---|---|
| cargo fmt --all -- --check | pass |
| cargo clippy --locked --offline --all-features --all-targets -- -D warnings | pass |
| cargo test --locked --offline --all-targets | pass, default core and examples compile |
| cargo test --locked --offline --all-features --all-targets | pass, 86 Rust tests |
| cargo +1.85.0 test --locked --offline --all-features --all-targets | pass, 86 Rust tests on final implementation |
| cargo test --locked --offline --all-features --doc | pass, 1 compiled package example |
| RUSTDOCFLAGS=-Dwarnings cargo doc --locked --offline --all-features --no-deps | pass |
| python3 tools/check_package.py | pass: 31-file actual archive, default graph isolation, independent default/all-feature consumers |
| python3 tools/check_docs.py | pass: local file links and all 4 generator/revision provenance records |
| Five offline examples | pass; actual image example run with images feature |

The differential fixtures contain 213 expected scenarios: 172 core/wire, 25 recipe,
16 benchmark reports/scenarios. CPython 3.13.13 generated expectations from pinned
Python source; Rust consumes them. This is finite differential evidence, not a
claim of exhaustive equivalence. Full sibling Python/C++ suites were not rerun.

Review regressions cover never-restored abstentions, Python special whitespace,
redacted Debug, float roundtrip and compensated sums, extreme-weight overflow,
disabled Tokio drivers, cancellation, bounded multipart collision search, and
per-case flow validation retaining failure traces. TypeSafe evidence comprises
13 integration tests plus 2 internal multipart tests; requests use synthetic
scripted transports and an ephemeral localhost HTTP server. Initial sandbox
socket denials required running those tests outside the sandbox; that rerun passed.
Lint found two test MutexGuard lifetimes across awaits; lexical scopes fixed them.
Rustdoc found one numeric interval mistaken for a link; code formatting fixed it.

The package intentionally excludes private status, source manifests, fixtures and
development docs; it includes the standalone CRATE.md, source, license, Cargo
metadata and examples. Cargo warns about excluded integration tests during archive
creation; consumers build the extracted package successfully. No crate published.

Initial hosted run [39067871282](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39067871282)
at 78e18a5 passed documentation and the individual-feature/package job. Matrix
Clippy stopped on an older format-collection lint and a newer atomic-method
deprecation. The test builder now uses write!; the atomic call retains the MSRV
API with a narrow documented deprecation allowance. Local MSRV Clippy and relevant
tests pass after these corrections; the corrected hosted run passed as recorded below.
It covers 6 OS/toolchain jobs (Linux/macOS/Windows, stable/1.85.0), documentation,
and individual-feature/package verification. The final commit/run receipt is recorded below.

No live model calls, paid evaluation, real-document upload, public visibility,
release tag, registry publication or name reservation. Image tests parse headers;
full decoding and service acceptance remain unqualified. Performance unmeasured.

## Final candidate CI receipt

[Run 39068153607](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39068153607)
passed all eight jobs at b92ddf053282a6f9869f401008a8a2a7bfc099fb:
Linux, macOS and Windows each on stable and 1.85.0; documentation; individual
features and packaged consumers. Each platform checks formatting, compilation,
Clippy, default/all-feature tests, doctests and rustdoc. M1–M6 gates are complete.

The source siblings were rechecked clean at their pinned revisions. Final closing
changes touch documentation/status only; source, fixtures, dependencies and workflow
match this passing CI commit. Local documentation/manifest checks are repeated for
the closing commit. This distinction avoids claiming CI executed a later docs commit.

## Earlier setup evidence (historical)


2026-10-17, macOS aarch64, rustc 1.98.1 / cargo 1.98.1.
Implementation snapshot: bootstrap source from initial commit 4cf2497; subsequent
handoff documentation does not add semantic runtime code.

## Local bootstrap

- cargo check --locked --offline --all-targets: passed.
- cargo clippy --locked --offline --all-targets -- -D warnings: passed.
- cargo test --locked --offline --all-targets: passed with **0 tests**.
- cargo test --locked --offline --doc: passed with **0 doctests**.
- cargo doc --locked --offline --no-deps: passed.
- The first fmt check found a trailing blank line; cargo fmt corrected it.
  Final cargo fmt --all -- --check: passed.

## Reference evidence

The pinned clean Python checkout generated 23 answer cases, 5 complement cases,
10 wire decode cases. Fixture file records exact source revision and generator
hash. These are Python outputs, not Rust parity results. Full Python/C++ test
suites and live providers were not run.

## External state and limits

The private GitHub repository was created. CI covers Linux/macOS/Windows on stable
and 1.85.0, plus documentation checks; configuration alone is not a passing run.
No semantic implementation, Rust parity reader, live smoke, performance benchmark,
model qualification, package publication or crate reservation exists. Crates.io
API lookup returned 403 and remains inconclusive. Future release gates are open.

## Handoff checks before push

- Documentation checker: 22 Markdown files and 39 local file links resolve;
  fixture revision and exporter hash match. This is file-link validation, not
  Markdown anchor or external-URL availability checking.
- Status manifest validate --git: valid; pre-push dirty/unpushed state expected.
- GitHub repository visibility readback: PRIVATE.
- cargo package --list --allow-dirty: inspected. Anchored include patterns exclude
  status/docs/fixtures and retain only Cargo metadata/lock, README, LICENSE and src.
  This is a contents check, not a published or full package verification.
- New local research dossier/topic links resolve.

Initial clean/pushed registry check passed at 6e257e5 after the first push.

## CI configuration refresh

Initial hosted run flagged deprecated Node 20 action versions. Official GitHub
release API readback on 2026-10-17 identified actions/checkout v7.0.1 and
actions/setup-python v7.0.0; workflow updated to those exact tags. A new hosted
run verifies the revised workflow. Added explicit LF attributes for portable
source/fixture hashing. Seed fixture regeneration was byte-identical and both
reference source checkouts remained clean.

## Observed hosted results

- [Initial run 39064650863](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39064650863)
  at 6e257e502e04f1b43614a9e5fb2276508238fffc: all seven jobs passed.
- [Updated run 39064742276](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39064742276)
  at 0363816f09a44d79ee30e320110f8b1b4b316f40: all seven jobs passed with current
  action versions. This covers Linux, macOS, Windows on stable and 1.85.0 plus
  the documentation job. Rust suites contain zero tests; no semantic qualification.
- The closing commit changes documentation/status only. The Rust source, Cargo
  manifest, fixtures and CI workflow match the updated passing run; local document
  checks are repeated after those text edits. Do not imply hosted CI ran on a
  later documentation commit before its actual result is observed.
- Official crates.io Git index cross-check: both hyphen/underscore entries absent,
  known serde entry accessible. Name appears unregistered; not reserved.

## Bounded live-check preparation — 2026-10-17

- `python3 -m unittest discover -s tests -p 'test_triage_*.py'`: 19 passed locally.
  Ten scorer tests cover metric partitions, null denominators, strict malformed
  evidence, policy consistency, shared usage and exact file hashes. Nine runner
  tests cover planning, budgets/bytes, source/dataset drift, key omission, complete/
  partial/malformed runs, process launch failure and timeout/interruption cleanup.
  Subprocesses are mocked; these are tool correctness checks, not provider outcomes.
- Default `python3 tools/run_triage_check.py`: plan only; 12 cases, 1722 input bytes,
  requested_model/max_calls null, ready_to_invoke false; no live artifacts or calls.
- Frozen dataset SHA-256:
  cf7d47ba462d56c647431f1a7881fcf316500cb509d354259506847004650fea.
- Documentation/file-link/provenance checker and git diff whitespace check passed.
- Existing closing HEAD 4735d9923d8b7b924af1ce046a64c701f99ba365 was verified clean,
  matching remote main, with all eight jobs passed in
  [CI 39074703366](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39074703366).
- New workflow adds the Python tests to each OS/toolchain job. Hosted results for
  this preparation change will be recorded separately after push.

No hosted inference occurred. The model and call ceiling remain unset. Synthetic
labels are assistant-authored and unreviewed; ambiguity probes are exploratory.

### Preparation CI result and local correction

[CI 39076027736](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39076027736)
at c78bd05078ad3e3f6af1a7ccaf2e70025fec71cb completed: six jobs passed, both Windows
jobs failed only the new scorer Unicode-fixture test. All Rust and consumer checks
passed. Python 3.12 on Windows used cp1252 for a test's Path.write_text; corrected
that fixture to specify encoding="utf-8". All 19 tests pass locally after the fix.
The corrected test has NOT yet run in hosted Windows CI.

Explicit GitHub repo/API readbacks after the preparation push returned PUBLIC,
contrary to the prior PRIVATE record. No visibility mutation was performed. Jason
was asked whether public is intentional or private should be restored. The UTF-8
fix and corrected status/CI receipt are committed locally but further pushes are
held pending that answer. No hosted model calls were made.

## Public visibility resolved — 2026-10-17

Jason confirmed public visibility is intentional for crates.io distribution.
The visibility blocker and push hold are removed; no setting change is needed.
Proceed with the UTF-8 correction push and hosted verification. Cargo publication
remains disabled during release preparation; no package upload or live call occurred.

## Public candidate verification complete — 2026-10-17

[CI 39079995335](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39079995335) passed all eight jobs at
0c311756b9572fbf44a45c2ad4b3c8b669a11f99, including the corrected UTF-8 fixture on
Windows stable/1.85.0. Nineteen tool tests, existing Rust/consumer checks, individual
features and package consumers all pass. Local package audit independently passed
31-file archive/default dependency isolation/both extracted consumers. Crates.io API
and hyphen/underscore sparse entries returned 404; serde control returned 200.

Public distribution is intentional; no visibility blocker remains. Portfolio active,
execution ready for release preparation. Optional live-model scope is still unset,
not a package-engineering blocker. publish=false remains; no upload, live inference
or credential inspection occurred. Closing updates only change documentation/status;
source/tests/workflow match the passing run above.

## Crates.io alpha preparation — 2026-10-17

Retained candidate 0.1.0-alpha.1, added registry discovery/docs.rs metadata, packaged
CHANGELOG.md, and replaced publish=false with a crates.io-only allowlist for dry-run.
Package checker now rejects all unexpected archive paths. All optional features
will be built by docs.rs. No source API/behavior change; corrected a frame-timestamp
documentation mismatch found by independent review.

Local package/extracted consumer checks, one all-feature doctest, and online
`cargo publish --dry-run --locked --all-features` passed at 2640da883ee6b5100526d4052d55917bf50396a9.
The initial offline dry-run failed because registry metadata was unavailable;
updated CI/docs use the verified online command, which still suppresses upload.
32-file archive, 54439 bytes, SHA-256
`a7496cd603c3e9009b73d01647372e6172f9d8fe833ce4804b325d45e08d3c90`.
Logs/receipt are under ignored target/release-check. Final hosted CI is 39080731154,
result pending when this entry was written. Actual upload/version tag and registry/
docs.rs acceptance remain unperformed. Credential authentication is unverified.

## Final alpha-preparation CI receipt — 2026-10-17

[CI 39080731154](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39080731154)
passed all eight jobs at 2640da883ee6b5100526d4052d55917bf50396a9: Linux/macOS/Windows
stable and 1.85.0, documentation, feature/package checks and the new publish dry-run.
Preparation is complete. Portfolio active; execution ready for exact-version upload
direction. No registry upload, release tag or live model request occurred. Closing
edits record status/evidence only; tested package inputs and workflow are unchanged.

## Published alpha 0.1.0-alpha.1 — 2026-10-17

Jason explicitly directed publication. Updated release wording, committed
30b827deebc5f25e4b31a9a9843437488f79458e, reran the archive/downstream checks,
all-feature doctest and publish dry-run successfully, then ran cargo publish --locked.
Cargo reported Published; registry created_at is 2026-10-18T00:02:35.550910Z.
The registry, downloaded archive and local archive share SHA-256
89da5d2536113c2cc55b2a645a95e29da1411415f93d53cb7cd14c77a8c7c8a4 (32 files, 54434 bytes).
Downloaded .cargo_vcs_info.json matches the published commit. Pushed annotated
v0.1.0-alpha.1 at that revision. Fresh crates.io consumers passed with default and
optional TypeSafe/images/blocking features; no model invocation was involved.

docs.rs initially returned 404 while processing; subsequent main/TypeSafe/image/
blocking/TimeLimited pages returned 200. Existing Cargo credentials were used through
Cargo; no credential value was printed or added to artifacts. Release CI 39081286724
is completing; exact final result will be appended. No hosted inference or model
quality acceptance occurred. The immutable release is public and installable.

## Publication closed — 2026-10-17

[Release CI 39081286724](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39081286724)
passed all eight jobs at published revision 30b827deebc5f25e4b31a9a9843437488f79458e.
Remote annotated tag v0.1.0-alpha.1 dereferences to that same SHA. Registry package,
checksum, docs.rs optional APIs and fresh default/optional registry consumers are
verified. Publication is complete; portfolio remains active. Closing changes only
record documentation/status and do not alter the immutable published package.

## Rust best-practices review — 2026-10-17

Unreleased changes based on ac5323c1ffab3d8d485d2f1077f6ba84d3a446ed; published
alpha.1 unchanged. [Review](../docs/reviews/2026-10-17-rust-best-practices.md).

- Final `cargo test --locked --all-targets`: 54 tests passed; all-feature variant:
  88 tests passed, including two new flow cancellation regressions.
- Four doctests passed with default/all features on stable, and all features on
  Rust 1.85. Strict all-target/all-feature Clippy passed on stable; library Clippy
  passed on 1.85. `cargo fmt --all -- --check` and warnings-denied rustdoc passed.
- `cargo +nightly miri test --locked --no-default-features --test core_parity
  --test wire_contract`: all 12 tests passed (7 core, 5 wire); nightly 1.101.0
  5d8fec066. This bounded interpreter run excludes networking/runtime integration.
- cargo-audit 0.22.2: root and standalone consumer locks each contain 137 dependency
  records; zero known vulnerabilities, warnings or ignored advisories, including
  strict `--deny warnings` runs. RustSec database has 1338 advisories at
  999ec89d5d3f10f20be14750ec8c2d8b44e0ac9b. Current-known-advisory evidence only.
- Package archive/default dependency isolation/both extracted consumers passed.
  Documentation links, fixture provenance and workflow YAML parsing passed.
- An initial default-feature run stalled in the new regression despite passing
  all-feature tests. A one-poll assertion made the failure immediate; clearing only
  this crate's build artifacts and rebuilding made it pass. This supports stale
  local build output, not a feature-specific source defect. Both full suites,
  all-target strict Clippy and rustdoc passed after cleanup. Hosted results follow.
  No live provider calls or publication.

Raw outputs remain ignored under target/best-practices. Miri toolchain installed
without changing the default toolchain. Source performance is not benchmarked.

Review source commit: 46cda9a69be953a0139e5c8875c273f6f3e52bce.
[CI 39083203184](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39083203184)
and [dependency audit 39083203209](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39083203209)
were queued after the push; final receipts follow.

## Review verification complete — 2026-10-17

[CI 39083203184](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39083203184)
passed all eight jobs at 46cda9a69be953a0139e5c8875c273f6f3e52bce: Linux/macOS/Windows
stable and Rust 1.85, documentation and feature/package verification. Every matrix
job also passed the independent consumer and 19 Python tooling tests.
[Dependency audit 39083203209](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39083203209)
passed both strict lockfile scans with cargo-audit 0.22.2. The full default and
feature matrix reproduce the cancellation regression successfully in fresh CI.

Review complete, changes unreleased. Closing edits only record status/evidence;
source/tests/workflows match the passing revision. Published alpha.1/tag remain
unchanged. No live provider calls or performance qualification occurred.

## Open-source readiness review — 2026-10-17

Applied the owner-supplied 87-item skill; starting HEAD 48006c8. Full item statuses
and sign-offs are in [the assessment](../docs/reviews/2026-10-17-rust-open-source.md).

- Gitleaks 8.30.1: all fetched branch/tag history, initially 22 commits/~910KB, zero
  findings. No rotation/history rewrite. Current-tree machine paths removed;
  prior public history preserved. Full scan repeats at final source commit.
- cargo-deny 0.20.2: fresh advisories/bans/licenses/sources pass for both locks, with
  eight explicit license IDs and no advisory ignores. Duplicate base64/windows-sys
  warnings remain visible. cargo-audit 0.22.2 strict scans pass for both locks.
- cargo-machete 0.9.2: no unused dependencies. Cargo lint/fmt and package consumers pass.
- All 10 effective feature combinations pass all-target checks. Five examples run,
  four doctests and complete README example pass. Rust 1.85 check passes. Nightly
  docs.rs HTML/JSON build with warnings denied and inspected optional API labels.
- API review from source/generated rustdoc: 47 structs, 9 enums, 4 extension traits,
  6 aliases,7 constants, 19 modules, 199 local functions/methods, 47 public fields.
  Existing exhaustive types/open traits and explicit IndexMap/serde_json/serde
  exposure retained. No automated semver comparison or new performance measurement.
- Local precommit unreleased archive: 34 files, 64598 bytes, SHA-256
  841dda032ef11919d5fbd2083e8d7a8aa83c8aeb3ed432c2b67feca464ef2313. Required NOTICE.md/LICENSE-PYTHON verified in
  actual archive; default runtime/network isolation and both downstream builds pass.
  This archive is not the immutable published alpha and has not been uploaded.
- CPython license copied verbatim from 3.13.13 commit
  01104ce1beb3135c2e0c01ec835b994c1f55a1c0; SHA-256
  78b12c3a81360b357002334f0e70ea0e92eebf7a9b358805c03c48484945f3bb.
- GitHub reporting/secrets/push-protection/Discussions settings enabled/read back.
  Active tag ruleset 25325227 prevents v* deletion/update without bypass. Main
  protection and trusted-publisher configuration remain unperformed proposals.
  One registry owner; 2FA unverified. No Actions secrets/environments observed.

Hosted source verification follows after push. No new crate, public release
announcement, live provider call, owner invitation or credential was created.

## Open-source technical verification complete — 2026-10-17

Source commit `d493ac9521639c7d715d7df76c8e2f9fabc46ef8` passed all ten hosted jobs:

- [CI 39084379172](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39084379172):
  eight jobs, Linux/macOS/Windows stable and 1.85; full regression/doctest/consumer
  suites; all ten feature closures, examples, package consumers and publish dry-run;
  nightly docs.rs feature labels and documentation/provenance validation.
- [Supply chain 39084379180](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39084379180):
  both strict advisory scans, both full license/advisory/bans/source policies, and
  recursive unused-dependency scan. Duplicate transitive-version warnings visible.
- [Secret scan 39084379157](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39084379157):
  full fetched history with redaction and pinned Gitleaks archive checksum.

Local final source scan covered 23 commits/~989KB with zero findings. Closing edits
only reconcile docs/status and broaden .env ignore coverage into nested directories;
`git check-ignore` confirms root/nested env, editor and local config paths. No source,
test, dependency or workflow change after the passing commit. Local docs/status/scan
checks are repeated for closing; hosted results above refer to the exact source SHA.

Audit execution complete, not a final launch approval. Ownership/trademark,
contribution policy, conduct contact, second owner/reviewer, 2FA and branch/OIDC
activation remain open. The original crates.io alpha/tag are unchanged; GitHub
release 416156626 is a draft. Issue 3 tracks the existing Unicode diagnostic gap.
No new registry publication, public announcement or hosted model call occurred.

## Alpha.2 publication receipt — 2026-10-17

Jason explicitly requested this new release. `cargo publish --locked` succeeded
at source `291c8cca0264ed341089af39001d52469e4dd1c9`; crates.io created_at is
`2026-10-18T01:34:47.109219Z`. Version **0.1.0-alpha.2** is not yanked, declares
`MIT AND Python-2.0`, and retains Rust 1.85/edition 2024.

- [Crates.io](https://crates.io/crates/semantic-operators/0.1.0-alpha.2)
- [API docs](https://docs.rs/semantic-operators/0.1.0-alpha.2/semantic_operators/)
- [GitHub prerelease](https://github.com/jasonduncan/semantic-operators-rs/releases/tag/v0.1.0-alpha.2)
- Archive: 34 files, 64598 bytes; SHA-256
  `24fdf2737704e518d87bb9174dc16436d7ac408c6eab12f32f82387ada59e8f3`.
- Annotated tag `v0.1.0-alpha.2`: object `b315364d356af21bf6e7ba975f6a428a3d770f00`,
  dereferencing to the published source SHA. Remote tag verified. GitHub release
  is published (not draft), marked prerelease, at `2026-10-18T01:35:24Z`.

Local candidate, registry checksum and downloaded archive match. Archive VCS
metadata matches the released revision without a dirty marker. Downloaded NOTICE.md
and LICENSE-PYTHON match source. Fresh crates.io consumers passed with default
features and with TypeSafe/images/blocking; no model dispatch. docs.rs initially
returned 404 while building, then all five checked main/TypeSafe/image/blocking/
TimeLimited pages returned 200. Initial curl metadata lookup returned 403; the
subsequent Python registry verification and Cargo upload succeeded.

Exact release-source hosted checks all passed (ten jobs total):

- [CI 39086636460](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39086636460):
  eight platform/MSRV/documentation/feature/package jobs.
- [Supply chain 39086636454](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39086636454):
  dependency advisories/licenses/bans/sources and unused dependencies.
- [Secret scan 39086636446](https://github.com/jasonduncan/semantic-operators-rs/actions/runs/39086636446):
  full-history scan.

Local four doctests, extracted package consumers, all-feature publish dry-run,
full-history Gitleaks, docs/provenance and whitespace checks passed before upload.
Existing Cargo credential provider was used; no credential value was printed.
No live model calls, performance qualification or additional governance/account
sign-off is implied. Main protection/trusted publishing remain proposals. Prior
alpha.1 archive/tag and its old GitHub draft are preserved. Closing commit changes
only docs/status; the hosted receipts above identify the exact release revision.
