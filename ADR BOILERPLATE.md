# ADR BOILERPLATE 

### Clean Markdown ADR Template

# ADR-0000: [Short Imperative Title]

* **Status:** Proposed | Accepted | Superseded by ADR-XXXX | Deprecated
* **Date:** YYYY-MM-DD
* **Scope:** [Module / Package / Workspace]
* **Deciders:** [Name / Role]
## 1. Context & Problem Statement

Describe the specific operational trigger, friction point, or system constraint that necessitated an architectural change.

* **Observed Failure / Bottleneck:** What failed, degraded, or introduced friction in the previous setup?
* **Core Assumption:** What constraint must hold true (e.g., local-first execution, sub-10ms transition latency, zero third-party telemetry)?
## 2. Decision Drivers & Constraints

List the hard boundary checks used to evaluate candidates:

* **Determinism:** Must yield identical outputs given identical inputs and state history.
* **Inspectability:** State, execution logs, and configurations must be auditable in plain text (Markdown, JSON, raw logs) without proprietary tooling.
* **Zero-Black-Box Guarantee:** Avoid closed runtimes or non-exportable cloud state.
* **Dependency Surface:** Keep third-party module bloat to a minimum to reduce attack surface and maintenance churn.
## 3. Evaluated Alternatives

Provide a concise breakdown of the architectures or libraries considered.

### Option 1: [Candidate Name]

* **Pros:**
  * Clear structural advantage or mechanical fit.
* **Cons / Disqualifiers:**
  * Why this failed the decision drivers (e.g., ambient state dependencies, hidden cloud locks, non-deterministic scheduling).
### Option 2: [Candidate Name] (Selected)

* **Pros:**
  * Direct alignment with constraints and reproducible local behavior.
* **Cons / Disqualifiers:**
  * Accepted friction points (documented below under Consequences).
## 4. The Core Decision

State the concrete architectural choice and structural boundary.

> We will [implement / replace / isolate] `X` using `Y` across `Z`.

### Implementation Topology & Interface Contract

```
export interface StateTransition<TState, TEvent> {
  readonly current: TState;
  readonly event: TEvent;
  next(): TState;
  validate(): boolean;
}
```

* **Runtime Isolation:** Where does this live? (e.g., isolated container, pure core library, sandboxed CLI).
* **Persistence / State Storage:** How is state serialized? (e.g., flat Markdown frontmatter, local SQLite, deterministic event log).
## 5. Trade-offs & Consequences

Document the deliberate sacrifices and maintenance overhead accepted by adopting this design.

| Dimension | Impact | Operational Mitigation |
|---|---|---|
| **Complexity** | More boilerplate required up-front | Scaffolding script or typed generator | 
| **Performance** | Memory overhead for local snapshotting | Bound log size to 1,000 entries | 
| **Edge Cases** | Concurrent writes on local file systems | Atomic file write + rename lockfile | 
### Intentional System Limits

* It is NOT designed to handle distributed multi-tenant real-time sync.
* It will fail if pushed past `N` concurrent operations without an explicit job queue.
## 6. Verification & Audit Runbook

Concrete commands and checks to verify that the implementation satisfies the decision drivers.

1. **Deterministic Test Execution:**

```
pnpm test:state-determinism
```

2. **Boundary / Package Check:**

```
pnpm lint:boundaries
```

3. **Rollback / Recovery Path:**
   * Step 1: Revert commit via `git revert <sha>`
   * Step 2: Re-run migration/rollback script if local schema altered via `pnpm run db:rollback`

⠀
### Raw Copy Snippet (Shell Generator)

To scaffold this directly into a repository without copy-paste formatting issues:

```
mkdir -p docs/decisions
cat << 'EOF' > docs/decisions/0001-template.md
# ADR-0001: [Title]

- **Status:** Proposed
- **Date:** $(date +%F)
- **Scope:** [Scope]
- **Deciders:** [Deciders]

## 1. Context & Problem Statement
## 2. Decision Drivers & Constraints
## 3. Evaluated Alternatives
## 4. The Core Decision
## 5. Trade-offs & Consequences
## 6. Verification & Audit Runbook
EOF
```