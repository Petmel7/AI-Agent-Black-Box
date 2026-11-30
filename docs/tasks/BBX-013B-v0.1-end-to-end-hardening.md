# BBX-013B: v0.1 End-to-End Hardening

- **Status:** Approved
- **Owner:** Implementation Chat
- **Review:** Review Chat
- **Depends on:** BBX-013A completed at a committed reviewed baseline
- **Delivery risk:** High
- **Execution profile:** High
- **Risk triggers:** cross-process lifecycle, restart recovery, local durability,
  artifact integrity, idempotency, duplicate delivery, queue processing,
  PostgreSQL/PGMQ/storage infrastructure, browser authentication, export
  integrity, secret handling, and exact cleanup ownership
- **Architecture:** Accepted ADR-0014; accepted ADR-0001 through ADR-0013 remain
  unchanged

## Goal

Prove the complete supported v0.1 journey from a locally spooled Codex-compatible
run through upload-failure restart recovery, duplicate-free ingestion,
processing, private review, and independently validated Export V1 output without
inventing independent test evidence from a successful test-command invocation.

## Context

Earlier tasks test each boundary independently. BBX-013A adds the last product
surface, Export V1. The remaining delivery risk is whether the accepted
contracts compose under real process, retry, database, queue, storage, Web, and
browser lifecycles without identity drift, duplicate evidence, secret leakage,
or unowned resources.

Option 2 is the selected architecture: the deterministic Codex-compatible child
emits the documented command-execution observations for a test command, and the
accepted ADR-0009 mapping preserves that invocation strictly as command
evidence. No independent canonical test-evidence capture boundary exists in
this journey, so the absence of `test.run.finished` must remain explicit through
the core projection, findings, summary, dashboard, and Export V1.

## In Scope

- One deterministic full-system acceptance harness over production entrypoints
  and supported public boundaries.
- A controlled first artifact-upload failure, collector process restart, and
  explicit bounded retry from the same retained SQLite spool.
- Intentional identical batch/artifact delivery replay and exact duplicate-free
  database assertions.
- Real relay/worker processing through current core, files, findings, and
  summary projections.
- Authenticated production Web review and Export V1 download/independent parse.
- Canonical command and usage evidence, a successful test-command invocation
  represented strictly as command evidence, and explicit absence of independent
  canonical test evidence through every derived and presentation boundary.
- Cross-process readiness, deadlines, output ownership, sanitized diagnostics,
  failure propagation, and exact cleanup for the new full-system harness.
- Only narrow product fixes required to satisfy already accepted contracts.

## Out of Scope

- New product semantics, export format changes, new events, new queues, new
  processing intents, schema redesign, alternate agent adapters, or additional
  dashboard features.
- An independent canonical test-evidence capture boundary, new provider mapping,
  test-report parser, direct spool/database injection, or fabricated
  `test.run.finished` event.
- Automatic deletion/retention of acknowledged spool data, background collector
  daemon, byte-resume credential persistence, or silent retry loops.
- Real external Codex, Supabase cloud, public internet, GitHub/PR/CI product
  integration, compliance/SIEM export, accounts/RBAC/SSO, policy, or LLM calls.
- Replacing accepted process-ownership architecture merely to make a test pass.
- Broad flake suppression, arbitrary sleeps, retries that hide first failure,
  timeout inflation without phase evidence, or process/prefix/shared-root cleanup.

## Architecture Constraints

- Implement only after BBX-013A is Done and ADR-0014 is Accepted.
- Exercise production CLI, ingestion, database/queue, worker, Web launcher,
  dashboard authentication, and export parser boundaries. Fixtures may replace
  only external Codex, object-storage, and trusted-proxy behavior at explicit
  existing ports.
- Use a fresh isolated PostgreSQL 16/PGMQ database and test-owned storage
  fixture. Never access a developer/shared database, default PostgreSQL port, or
  production credential.
- Create one high-entropy run identity and exact test-owned directories, ports,
  credentials, container, and process records. Cleanup targets only those exact
  validated resources.
- Preserve the wrapped child outcome when delivery fails. Restart uses a fresh
  collector process and the original spool; it does not rewrite IDs or payloads.
- The duplicate proof resends identical persisted bytes/identities through the
  real idempotency boundary. It must not insert duplicate rows directly.
- Wait on observable bounded state transitions, not arbitrary sleeps. Every
  phase has one absolute deadline with cleanup reserve and sanitized progress.
- Production defects may be fixed only within accepted contracts and with
  focused mutation/regression proof. If success requires a new trust/process
  boundary, schema meaning, export version, dependency, or ADR change, stop and
  return to architecture.
- ADR-0009 remains unchanged. A documented Codex command execution maps only to
  `command.started` and `command.finished`; command success is not independent
  test proof and must not become `test.run.finished`, inferred test counts, a
  test pass/fail outcome, or a test-success claim.
- This correction does not require a new ADR because it enforces the accepted
  ADR-0009 provider mapping and the existing projection, presentation, and
  export contracts rather than changing a process, trust, or canonical evidence
  boundary.
- If implementation requires canonical independent test evidence, a new
  provider mapping, a test-report parser, direct spool/database injection, or
  any other capture boundary, stop and return to architecture for a separate
  ADR and task.
- Do not weaken BBX-012C delegated Playwright ownership or broaden repository
  cleanup authority. The top-level harness owns only its direct processes and
  exact resources; Playwright/CI retains browser-descendant ownership.

## Required Changes

### Deterministic journey fixture

- Provide a minimal Codex-compatible JSONL child that generates a real supported
  wrapped run with canonical command and usage evidence, a successful
  test-command invocation represented strictly as command evidence, explicit
  absence of independent canonical test evidence, and Git before/after evidence.
- The child must actually invoke the deterministic test command and emit its
  documented Codex command-execution start and completion observations with the
  real exit code and outcome. It must also emit the documented turn lifecycle
  and usage observation needed by the existing adapter. It must not emit,
  inject, or imply `test.run.finished`.
- Create a temporary Git repository and deterministic changed files without
  modifying the project checkout.
- Use content containing safe secret/XSS/path sentinels to prove local redaction,
  inert rendering, and export exclusion.
- Use the real CLI configuration/composition and retained SQLite spool. Do not
  build database fixtures that bypass collector or ingestion for the primary
  run.

### Failure, restart, and duplicate proof

- Make the first authorized artifact transfer fail after durable local capture
  and before server verification, then let the original collector process exit.
- Assert the wrapped outcome remains primary, the spool retains pending work,
  no credential/capability is persisted, and the backend has no falsely verified
  artifact.
- Start a fresh CLI process over the same spool and run one bounded explicit
  retry against healthy ingestion/storage fixtures.
- Capture the exact accepted batch body and artifact identity, replay them
  through the real server boundaries, and assert accepted/already-accepted or
  verified idempotent results without conflicts.
- Assert exact canonical run, event, sequence, batch receipt, artifact
  declaration/upload, processing-intent, and application-receipt counts before
  and after duplicate delivery.
- Assert that the test-command invocation produces one linked
  `command.started`/`command.finished` lifecycle with its real successful exit
  outcome, that no `test.run.finished` event exists, and that exact replay
  creates neither duplicate command events nor any test event.

### Processing and review proof

- Run the real relay and worker against PGMQ until the exact run reaches current
  compatible core, files, findings, and summary state and the exact queue
  message is archived.
- Assert projector versions/fingerprints, receipt idempotency, artifact hash and
  file-list integrity, finding references, summary support graph, and explicit
  presentation state.
- Assert the existing production representation of missing independent test
  evidence: the core projection has `testObservationState: not_observed`, an
  empty test projection, and null `total`, `passed`, `failed`, `skipped`, and
  `todo` test-count aggregates. For this Codex fixture, the unchanged usage
  mapping also yields `evidenceCompleteness: incomplete` with the exact sorted
  completeness reasons `['usage_measurement_unavailable']`; test absence remains
  represented separately and no command outcome contributes a successful-test
  observation.
- Assert that findings and summary inputs contain zero successful test
  observations, preserve the existing unavailable-test findings/limitations,
  and make no testing, correctness, or task-success claim from the command exit.
  The production processing rows must all be `READY`, with exact currentness of
  `incomplete` for core and `ready` for files, findings, and summary. Findings
  and summary retain their exact production `unknown` outcomes and the summary
  contains the `limitations.tests-unavailable` claim.
- Derive the journey's presentation through the production mapper and assert
  its exact `INCOMPLETE` state. The journey must not require `PASS`, relabel
  missing independent test evidence as complete coverage, or weaken current
  production semantics to obtain a positive presentation.
- Start the production Web build/launcher with isolated dashboard/proxy/cursor
  credentials and test-owned loopback listeners.
- Through Chromium, authenticate at the real proxy boundary, find the exact run,
  inspect its independent states, verify the exact production representation
  `Observation state: not_observed` and the empty-state warning that absence is
  not a pass, and show the successful command execution, usage, Git evidence,
  file processing, compatible findings/summary, and evidence navigation before
  downloading its Export V1 bundle.
- Independently parse the downloaded bytes with `@blackbox/export`; compare
  canonical identities, counts, hashes, references, fingerprints, outcomes,
  support graph, processing currentness, core completeness reasons, the test
  command as command evidence, and the absence of canonical test events against
  server-side persisted truth. The parsed bundle must retain the empty test
  projection, `not_observed` state, null counts, unavailable-test
  findings/limitations, and `INCOMPLETE` presentation without claiming that
  tests passed because the command exited successfully.

### Harness lifecycle and diagnostics

- Allocate exact collision-resistant output/spool/storage paths and loopback
  ports using the accepted production allocation boundaries.
- Emit sanitized phase/result records with no raw credentials, signed cursors,
  database URL, storage key, evidence body, or authorization header.
- Propagate independently: primary journey result, child/process outcomes,
  cleanup result, and timeout/watchdog result. Cleanup failure cannot turn a
  product failure into success or erase the primary cause.
- On every success/failure path, stop direct owned services, verify exact
  listener/process absence, remove only exact current-run paths, remove the
  exact test container, and preserve unrelated resources and shared roots.

### Documentation

- Document one authorized local acceptance command, required infrastructure,
  sanitized configuration, phase deadlines, failure interpretation, and exact
  cleanup audit.
- Record that the journey is a v0.1 acceptance proof, not a background daemon,
  performance benchmark, compliance certification, or production deployment
  recipe.

## Acceptance Criteria

- The primary run originates in the supported CLI boundary and uses one stable
  run/event/artifact identity set across failure, restart, and retries.
- The deterministic child emits documented Codex command-execution observations
  for a real successful test-command invocation and documented usage; the
  canonical batch contains the linked `command.started` and `command.finished`
  evidence and contains no `test.run.finished` event.
- The first artifact upload fails visibly; a fresh collector process recovers
  from the retained spool and completes delivery without stored credentials or
  fabricated evidence.
- Replaying the exact accepted batch and artifact work produces no duplicate
  canonical events, sequences, declarations, verified uploads, intents,
  projections, findings, claims/supports, or receipts.
- The real worker reaches one current compatible core/files/findings/summary
  state and archives only after mandatory processing succeeds. Core exposes
  `testObservationState: not_observed`, an empty test projection, null test
  counts, `evidenceCompleteness: incomplete`, and exactly
  `['usage_measurement_unavailable']`; processing currentness is exactly
  core=`incomplete` and files/findings/summary=`ready`; findings and summary
  preserve `unknown`, the `limitations.tests-unavailable` claim, and no
  command-derived test-success claim.
- The authenticated browser can review the run and its evidence, and the
  downloaded Export V1 independently validates and exactly matches persisted
  identities, counts, hashes, currentness, completeness reasons, fingerprints,
  findings, and support graph. Both surfaces show the exact production absence
  of independent test evidence, retain the successful test command only as
  command evidence, and derive `INCOMPLETE` rather than requiring `PASS`.
- The acceptance and mutation oracle rejects any implementation that creates
  `test.run.finished`, invents test counts or pass/fail outcomes, marks test
  evidence complete, or converts successful command execution into independent
  test proof or a testing-success claim.
- Secret, credential, connection, storage-key, raw unredacted, and hostile HTML
  sentinels do not appear in logs, browser output, URLs, export bytes, or retained
  test artifacts.
- A failure in any phase is nonzero, retains the primary cause, and still
  performs exact bounded cleanup. No owned process, listener, container,
  database credential, spool/output directory, `.next` child, browser report,
  or test result remains afterward.
- Concurrent or repeated fresh lifecycles use distinct resources and cannot
  remove or signal one another. The required gate passes from fresh processes
  without retries masking failures.
- No unsupported provider, policy, GitHub, account, compliance, retention, or
  post-v0.1 behavior is introduced.

## Required Tests

- Focused fixture tests for deterministic Codex JSONL command-execution and
  usage observations, the real test-command exit outcome, explicit absence of
  `test.run.finished`, Git evidence, redaction, upload failure, retained spool
  state, restart, exact replay, and sanitized diagnostics.
- PostgreSQL/PGMQ integration assertions for all pre/post-duplicate counts,
  tenant ownership, queue archive ordering, receipts, projection compatibility,
  support integrity, linked command lifecycle, empty canonical/projected test
  collections, `testObservationState: not_observed`, null test counts, and exact
  `evidenceCompleteness: incomplete`,
  `['usage_measurement_unavailable']`, processing-row `READY` states, and
  core=`incomplete` versus files/findings/summary=`ready` currentness.
- Browser assertions for real authentication, exact run selection, evidence
  navigation, the exact unavailable-test wording and `INCOMPLETE` presentation,
  successful command execution, usage, Git/file evidence, compatible
  findings/summary, inert sentinel rendering, export download, independent
  parsing, and hidden-tenant/missing-resource behavior.
- Export assertions comparing persisted truth with downloaded bytes for the test
  command as command evidence, absence of canonical test events, empty test
  projection, null counts, exact completeness reasons and processing
  currentness, unavailable-test findings/summary limitations, and absence of any
  command-derived test-pass claim.
- Mutation tests must fail when a fixture, mapper, projector, finding, summary,
  dashboard, or exporter creates `test.run.finished`, invents test counts or a
  pass/fail outcome, marks test evidence complete, or converts command success
  into independent test proof.
- Failure-injection cases at initial upload, retry response, ingestion
  acknowledgement, worker processing, Web readiness, export download, and
  cleanup, each proving primary/cleanup outcome separation.
- At least two fresh-process complete journey runs on the final state. Hosted
  Linux CI is authoritative for Linux process behavior; supported Windows local
  validation must remain deterministic without weakening platform-specific
  ownership.
- Regression gates for CLI, ingestion, worker, database, Web, production build,
  BBX-012C lifecycle, and Export V1.

## Validation

Run focused checks while editing, then once on the final state:

```text
pnpm install --frozen-lockfile
pnpm --filter @blackbox/database run db:generate
pnpm --filter @blackbox/database run db:validate
pnpm format:check
pnpm lint --force
pnpm typecheck --force
pnpm test --force
pnpm build --force
pnpm --filter @blackbox/web test:e2e
<the BBX-013B complete v0.1 journey command, twice from fresh processes>
git diff --check
git status --short --untracked-files=all
```

Use the CI-pinned PostgreSQL 16/PGMQ image on an explicitly authorized isolated
non-5432 loopback port, deploy all migrations from empty state, and provision
the exact queue idempotently. Use only cached/pinned dependencies and browser
revision unless installation or network access is separately authorized. Never
start Docker, use a database, or launch browser infrastructure without the
applicable authorization.

## Deliverables

- Deterministic complete v0.1 acceptance harness and fixtures.
- Restart/upload-failure, duplicate-delivery, processing, browser-review, and
  Export V1 proof.
- Narrow accepted-contract fixes discovered by the journey, each with focused
  regression/mutation evidence.
- Operations documentation and exact cleanup audit.

## Referenced Decisions and Documents

- `docs/product/v0.1-scope.md`
- `docs/architecture/overview.md`
- `docs/architecture/evidence-model.md`
- `docs/architecture/v0.1-delivery-sequence.md`
- `docs/architecture/decisions/ADR-0005-artifact-upload-and-integrity.md`
- `docs/architecture/decisions/ADR-0006-local-spool-and-delivery-state.md`
- `docs/architecture/decisions/ADR-0007-collector-redaction-and-bounded-capture.md`
- `docs/architecture/decisions/ADR-0008-local-git-evidence-and-attribution.md`
- `docs/architecture/decisions/ADR-0009-codex-exec-jsonl-adapter.md`
- `docs/architecture/decisions/ADR-0010-replayable-projections-and-processing-state.md`
- `docs/architecture/decisions/ADR-0011-versioned-deterministic-findings.md`
- `docs/architecture/decisions/ADR-0012-versioned-evidence-backed-summaries.md`
- `docs/architecture/decisions/ADR-0013-dashboard-read-boundary-and-presentation-semantics.md`
- `docs/architecture/decisions/ADR-0014-versioned-evidence-export.md`
- `docs/tasks/BBX-013A-versioned-evidence-export.md`
- `docs/review-guidelines.md`

## Risks

- A full-system harness can accidentally test fixtures instead of production
  boundaries; explicit seam inventory and persisted-truth assertions mitigate
  this.
- Retry orchestration can create false duplicate confidence; the test replays
  exact persisted identities and asserts database/receipt counts.
- Cross-process cleanup can damage unrelated resources; high-entropy exact
  ownership, retained handles, and post-cleanup absence/isolation checks are
  mandatory.
- Infrastructure contention can look like a product defect; monotonic phase
  evidence and one absolute deadline per phase support classification without
  silent retries.
- The journey is expensive and may become flaky; deterministic fixtures,
  serialized infrastructure ownership, fresh-process repetition, and hosted
  Linux confirmation are required.
- A successful test command can be mistaken for independent test evidence;
  negative canonical-event, projection, presentation, and export assertions
  make that semantic mutation fail the gate.

## Open Questions

None. Option 2 preserves ADR-0009 unchanged and requires no new capture boundary.
