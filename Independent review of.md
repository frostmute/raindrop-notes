# Independent review of
## **Independent review of**

**`frostmute/ONMA`**

I reviewed the current repository state around commit `23f5e127192f4dd383700af4ccaf46272ad57a74`, including the new `docs/PROJECT_AUDIT_AND_REVIEW.md`, the project/security/architecture docs, the host/store/IPC/executor/provider/Docker implementations, the Obsidian plugin, worker image, tests, and the recent sequence of commits.

My overall assessment is:

**ONMA is no longer a concept scaffold. There is a real, internally coherent control-plane implementation here. But** **`PROJECT_AUDIT_AND_REVIEW.md`****is closer to an architectural advocacy document than an independent audit. It repeatedly promotes implemented mechanisms into guarantees that have not yet been operationally demonstrated.**

The interesting part is that I do **not** think this undermines the project. Quite the opposite. The codebase is more substantial than I expected from the older project history. The main thing I would change now is the definition of “done.” ONMA has crossed from *architecture-building* into *systems validation*. The next milestone should therefore be proving the machine, not adding more rooms to the machine.

### **What I think ONMA genuinely has**

The strongest architectural decision remains the separation between **canonical authority** and **operator/runtime surfaces**.

The event store, typed aggregate model, expected-revision concurrency checks, command idempotency, host-owned projections, local authenticated IPC, artifact proposal boundary, employee blueprint/tenure distinction, bounded execution machinery, and explicit approval state transitions all reinforce the same architecture. This does not feel like a pile of unrelated agent features anymore. There is a recognizable control-plane kernel.

I particularly like the separation:

`human/operator UI → authenticated host authority → canonical state → governed execution → proposed output → host validation/import`

That is the project.

Likewise, separating employee blueprints from tenures is more important than it initially sounds. It gives ONMA a durable concept of organizational identity that isn’t simply “prompt X spawned agent Y.” That could become one of the project’s signature primitives.

The Docker adapter is also real rather than aspirational. It applies memory, CPU and PID limits, uses UID `10001`, drops all capabilities, can use a read-only root filesystem, validates the workspace mount, and explicitly refuses vault/Obsidian/Docker-socket-style mounts.

The store is likewise real: `events.jsonl` is fsynced, snapshot writes are atomic, snapshots contain SHA-256 verification, sequence continuity is checked, revision invariants are checked, malformed/torn records fail closed, and restart replay exists.

So I would **not** downgrade ONMA back to “prototype architecture.” There is legitimate engineering underneath it.

---

## **Where the audit overstates the current system**

|  **Audit claim**  |  **What I found**  |  **Assessment**  | 
|---|---|---|
|  **“tamper-proof host service” / “unalterable audit ledger”**  |  `events.jsonl` is append-only by program convention and recovery detects structural inconsistency. Events are **not hash-chained, signed, anchored, or WORM-protected**. A user with filesystem access can modify the journal and recompute a coherent replacement.  |  **Overclaim**  | 
|  State can be reconstructed “with mathematical certainty”  |  ONMA has strong deterministic replay and consistency checks, but not cryptographic provenance protecting the complete journal from an actor who can edit host state.  |  **Overclaim**  | 
|  Workers “cannot talk to internal cloud metadata IP addresses”  |  The provider endpoint policy blocks metadata/link-local destinations when traffic passes through ONMA’s provider client. But `DockerCliBackend.create_and_start()` does **not set a constrained Docker network**, so arbitrary worker code has normal container networking.  |  **Incorrect as a sandbox-wide claim**  | 
|  Hardened sandbox  |  Docker invocation has UID, memory, CPU, PID limits, `--cap-drop ALL`, workspace-only bind mount, and read-only root. Good foundation. But I found **no** **`--security-opt no-new-privileges`**, despite `docs/SECURITY.md` requiring it, and no provider-scoped egress control.  |  **Partially implemented**  | 
|  “Master company pause… all active and pending worker executions are immediately halted”  |  `EmployeeLifecycleManager.pause_company()` records `pause_company` and rewrites projections. I did not find it terminating active backend/container processes as part of that operation.  |  **Significant discrepancy**  | 
|  Pinned worker image  |  `Dockerfile.worker` pins its **base image** by SHA-256, which is good. But runtime `ContainerConfig` defaults to `onma-worker:latest`, a mutable local tag.  |  **Technically true at base-image level, overstated at runtime-image level**  | 
|  Secure Operations has **7 tabs**  |  Current `plugins/onma-headquarters/main.js` declares **9**: Overview, Lead, Plan, Team, Work, Approvals, Knowledge, Files, System.  |  **Stale audit detail**  | 
|  230 tests, “all passing”  |  There are extensive Python/Node test suites and `scripts/run_tests.sh`. However, I found **no GitHub Actions workflows and zero workflow-run history**, so I cannot independently validate “all passing” from repository evidence alone.  |  **Plausible, not independently evidenced**  | 
|  Core engine “fully implemented and verified”  |  `FIRST_LOOP_RUNBOOK.md` explicitly says **“prepared, not yet executed.”**  |  **Maturity overstated**  | 
|  Credentials are securely handled  |  Exactly-one-route credential selection and redaction are implemented. But credentials are still delivered as environment variables, and `docs/SECURITY.md` itself says the production credential backend is not selected yet.  |  **Good dev-stage implementation, not production secret isolation**  | 
The biggest technical issue in that table is the **network containment gap**.

The provider client has meaningful SSRF defenses. That protects code using the provider client.

But ONMA workers can execute arbitrary commands. The Docker launch presently does not impose a network namespace/allowlist/proxy-only route. Therefore:

```
worker → ONMA provider client → metadata IP
```

can be blocked while:

```
worker → curl/socket/custom Python → metadata/internal network
```

is not equivalently constrained.

That distinction matters enormously for the threat model ONMA itself claims.

---

## **The “immutable ledger” language should be corrected**

`onma_store.py` gives you a **durable, append-oriented, fail-closed event store**.

That is good.

It does not yet give you an **unalterable ledger**.

The `Event` record currently contains sequence, timestamp, command ID, event ID, type, aggregate identity, revision, payload, etc. There is no `previous_event_hash`, Merkle root, signature, external checkpoint, or other mechanism connecting event N cryptographically to event N-1.

Snapshot SHA-256 hashes establish that a snapshot matches the hash stored **inside the same snapshot envelope**. They are useful against accidental corruption but not against a malicious writer capable of modifying the snapshot and recalculating the hash.

Even a hash chain would only make tampering **evident**, not impossible, unless the head hash is periodically anchored somewhere independently trusted.

I would therefore change the terminology now:

**Current:** append-only, fsynced, consistency-validated canonical event journal.

**Future:** tamper-evident ledger, once hash chaining/signing/checkpoint anchoring exists.

That wording is both stronger technically and easier to defend publicly.

---

## **The pause switch surprised me**

This is probably the largest behavioral discrepancy in the audit.

`pause_company()` currently transitions canonical company state to `paused` and updates projections. I did not find corresponding logic in that path that enumerates active runs and kills worker processes/containers.

That means the phrase:

“When paused, all active and pending worker executions are immediately halted.”

describes the **desired safety semantics**, not what that method currently proves.

This should become a release gate.

If ONMA is fundamentally “governance above agents,” the emergency stop is one of the few features that absolutely has to be boringly, mechanically reliable.

I would expect a pause implementation eventually to look conceptually like:

```
commit PAUSE INTENT
        ↓
deny all new execution grants
        ↓
enumerate active run handles
        ↓
SIGTERM / docker stop
        ↓
bounded grace interval
        ↓
SIGKILL / docker rm -f if necessary
        ↓
persist terminal/cancelled state for every affected run
        ↓
verify zero surviving controlled runtimes
        ↓
record PAUSE COMPLETE
```

And crash recovery must make that operation idempotent.

That would be a proper emergency brake.

---

## **The market-positioning section needs rewriting**

The audit’s conclusion that ONMA “is necessary” is not something an architectural audit can actually establish.

More importantly, the competitive comparison is too broad.

Current LangGraph documentation explicitly describes **durable execution, persistence, failure recovery, human-in-the-loop approvals, state history and long-running stateful agents**. Its Agent Protocol also includes run/thread persistence, concurrency controls and append-style state history. 

So statements resembling:

ordinary agent frameworks lose state, don’t support approvals, and conflate execution with governance

are too sweeping in 2026.

But I don’t think that hurts ONMA’s differentiation.

It clarifies it.

LangGraph’s center of gravity is still **agent application orchestration**. Its own documentation describes it as an orchestration framework/runtime for long-running stateful agents. 

ONMA’s more interesting center of gravity is:

**A runtime-independent authority layer governing an organization composed of agents.**

That is substantially different.

I would position ONMA around:

**organizational authority + policy + spend + identity/tenure + containment + canonical records + human review**, while letting LangGraph, Agent Fleet, Claude Code, Codex, Pi, OpenHands, etc. remain replaceable execution substrates.

In other words:

```
LangGraph / Agent Fleet / Codex / Pi / Claude Code
                ↓
          execute work

              ONMA
                ↓
decides whether work may occur,
under whose authority,
using which resources,
with what budget,
inside which boundary,
and what becomes organizational truth.
```

That is a much stronger story than trying to claim everyone else lacks durable execution.

---

# **Where I think the project actually stands**

I would describe ONMA today as:

**A substantial pre-production governance control plane with a largely implemented canonical authority model and execution boundary, awaiting adversarial and end-to-end operational validation.**

That is a good place to be.

The audit currently describes it more like:

production-capable system awaiting one demonstration.

I think that’s about **one maturity rung too high**.

The fact that `docs/FIRST_LOOP_RUNBOOK.md` still says **prepared, not yet executed** is the single most important truth in the repository.

Until that loop has run against:

* a real provider,
* a real pinned worker build,
* the real Docker backend,
* a real secret,
* real approval,
* a real artifact,
* restart recovery,
* forced failures,
* and teardown inspection,
you have a large amount of **component verification**, but not yet **system verification**.

Those are different beasts. 🧪

---

## **What I would do next**

I would freeze feature expansion temporarily and run a **Proof Before Features** milestone:

1. **Correct the audit first.** Downgrade “tamper-proof,” “unalterable,” “cannot reach metadata,” “immediately halted,” “fully verified,” and the 7-tab description. Distinguish `Implemented`, `Unit-tested`, `Integration-tested`, `Live-verified`, and `Production-hardened`.
2. **Turn the First Complete Product Loop into the release gate.** Run it against the actual Docker backend and actual provider three consecutive times, exactly as the repo already proposes. Save machine-readable evidence for each run.
3. **Build a hostile-worker security harness.** Instead of testing cooperative workers, deliberately make a worker try `/etc`, parent mounts, `.env`, Docker socket, `169.254.169.254`, RFC1918 addresses, localhost host services, fork bombs, memory exhaustion, symlink escapes, secret printing, malicious artifact paths, and stale approvals. That will tell you vastly more than another 100 unit tests.
4. **Fix runtime containment before unattended autonomy.** Add `no-new-privileges`, explicit network isolation, a controlled provider-egress path, disk/quota handling, and ideally a seccomp/AppArmor profile. Your own security document already asks for most of this.
5. **Make Pause genuinely physical.** Pausing must revoke authorization **and** terminate existing controlled execution. Add kill/recovery tests covering process workers and Docker workers.
6. **Make the runtime image immutable.** Don’t reconcile against `onma-worker:latest` in production. Build the worker, resolve its image digest, and store/use the digest in the approved execution plan.
7. **Add CI immediately.** The test corpus is now big enough that “all tests passing” should never depend on a developer remembering to run a shell script. Put Python tests, Node tests, static/smoke checks, Docker build, and ideally a container-security test in GitHub Actions. Right now the repository has zero Actions run history.
8. **Upgrade the event journal only if the claim requires it.** If you want “tamper-evident audit ledger” as a product feature, add per-event hash chaining and periodically anchor the head hash externally. If not, simply use accurate language and keep the current durable event store.
9. **Do not start Phase 6/7 yet.** Webhooks, business connectors, remote collaboration and multi-tenancy multiply your attack surface. They should come only after the single-machine security and recovery story survives adversarial testing.
10. **After those gates pass, start integrating alternative runtimes.** This is where ONMA’s architectural thesis gets proven. If the same company/task/approval/budget/audit machinery can govern Agent Fleet today, Pi tomorrow and another runner next week, the “control plane, not agent framework” claim stops being positioning and becomes observable fact.

⠀
## **One architectural recommendation beyond the current audit**

I would make the **Execution Grant** a first-class object.

Right now several controls are distributed across task state, route configuration, credentials, tool registry, budgets, workspace rules and approval state.

I think those want to converge into an immutable host-issued capability:

```
ExecutionGrant
├── company_id
├── task_id
├── tenure_id
├── approved_revision
├── runtime
├── image_digest
├── workspace
├── provider_route
├── credential_ref
├── network_policy
├── tool_capabilities
├── token_budget
├── dollar_budget
├── wall_clock_deadline
├── artifact_policy
├── issued_at
├── expires_at
└── grant_hash/signature
```

The worker does **not** decide any of that.

The operator does not implicitly confer it merely by editing notes.

The runtime receives exactly one grant.

And every run record says:

`run_X executed under grant_Y`

That would compress a lot of ONMA’s philosophy into one inspectable primitive.

It also makes future runtime adapters much easier because you stop teaching each adapter the whole governance model. The adapter just has to faithfully execute an already-approved grant.

---

## **Bottom line**

I think the project is **worth continuing** and its core thesis has survived contact with implementation.

The recent coding work has solved enough of the original “is this just elaborate documentation around an Obsidian vault?” problem that I would no longer regard that as the primary risk.

The primary risk has changed.

It is now:

**ONMA’s documentation can outrun ONMA’s demonstrated guarantees.**

That’s fixable, and relatively cheaply.

The architecture doesn’t need another grand redesign. The next phase should be almost aggressively empirical: break the sandbox, kill the host mid-write, edit the journal, poison the worker environment, kill Docker halfway through reconciliation, pause while a model call is active, rotate a secret mid-run, reject an artifact, restart at every boundary, and make ONMA prove what it claims.

If it survives that crucible, **then** I would be comfortable calling the current architecture the foundation rather than the prototype.