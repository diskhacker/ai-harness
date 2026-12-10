# R06 foundation audit resolution

Normative amendment to R04, pending baseline review. No new dependencies or architecture.

- A01: Persist nonnegative redispatch_count on job, default zero; increment atomically with generation and outbox on stranded redispatch only. Cap independently of execution attempts.
- A02: Serialize admission via a singleton PostgreSQL quota guard row, then domain row, then job row. Under READ COMMITTED, recheck idempotency before counting nonterminal jobs and inserting. Every admission uses this lock order; no network inside transaction. Terminal transitions only reduce quota usage.
- A03: Reject duplicate decoded JSON member names at every nesting level before object conversion, including escaped equivalents. Bound bytes and nesting; test malformed UTF-8 and surrogate handling. Parser implementation remains pending; no new dependency approved.
- A04: Reconciler and consumer lock the same job row. If exhaustion commits terminal failure first, delivery is stale; if claim commits first, exhaustion cannot fail active work. Reconciler checks current generation and DEAD outbox under job then outbox lock. Relay never locks job.
- A05: Restrict artifact size_bytes to 0..9007199254740991 in database and API; reject overflow before converting bigint to number. Update machine-readable contract before implementation.
- A06: Persist nullable legal_hold_at on job; cleanup checks under job lock. Hold changes authorized and audited; audit retention must preserve records associated with held jobs. External deletion deferred.
- A07: Exact dependency versions remain unverified; resolve supported versions, license/security checks, lockfile and image digests before implementation acceptance.

Tests required: concurrent quota boundary, replay at quota, redispatch exhaustion, duplicate escaped keys, claim/exhaustion both orderings, artifact integer boundaries, hold/cleanup race. All runtime tests UNVERIFIED.

G0 autonomous resource-efficient AI harness; G1 model-independent foundation; G2 publish cumulative baseline and implement admission. N4 locked. This amendment alone is not the cumulative R04 package.
