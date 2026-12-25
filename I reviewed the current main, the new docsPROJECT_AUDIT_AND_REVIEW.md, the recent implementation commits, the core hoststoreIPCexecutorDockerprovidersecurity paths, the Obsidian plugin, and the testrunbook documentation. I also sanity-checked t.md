# I reviewed the current main, the new docsPROJECT_AUDIT_AND_REVIEW.md, the recent implementation commits, the core hoststoreIPCexecutorDockerprovidersecurity paths, the Obsidian plugin, and the testrunbook documentation. I also sanity-checked t
I reviewed the current `main`, the new `docs/PROJECT_AUDIT_AND_REVIEW.md`, the recent implementation commits, the core host/store/IPC/executor/Docker/provider/security paths, the Obsidian plugin, and the test/runbook documentation. I also sanity-checked the audit’s broader “agent frameworks don’t do governance” premise against current external material.

## **Independent assessment**

**ONMA has crossed the line from an architectural concept into a real, unusually coherent prototype.** The core design is not vapor: there is a canonical event-driven host, revision-controlled state transitions, local authenticated IPC, human approval paths, employee/tenure separation, bounded execution, artifact staging/import, provider adapters, reconciliation logic, and a substantial operator UI.

Where I disagree with the audit is **not mostly about whether the code exists**. It is about the audit promoting several properties from:

“there is code intended to enforce this”

to:

“the system demonstrably guarantees this.”

That promotion is premature.

My mental model of ONMA right now is:

**strong governance architecture + meaningful implementation + extensive unit-level verification + unproven integrated security/runtime envelope.**

That is a good place to be. But it is materially different from “core governance engine, execution sandbox, provider integration, and UI controls fully implemented and verified.”

---

## **Audit claims versus what I found**

|  **Claim in** `PROJECT_AUDIT_AND_REVIEW.md`  |  **My finding**  | 
|---|---|
|  **“tamper-proof host service” / “unalterable audit ledger” / “immutable append-only event store”**  |  **Overstated.** `onma_store.py` fsyncs appended JSONL events and verifies sequence/revision integrity during replay. Snapshots have SHA-256 checksums. That protects against torn/corrupt state and many consistency failures. It does **not** make the ledger tamper-proof. A user/process with filesystem access can rewrite old JSONL records and recompute a matching snapshot. There is no hash chain, MAC/signature, external anchor, WORM storage, TPM-backed attestation, etc. “Append-only by application contract” is accurate. “Unalterable” is not.  | 
|  **“power pulled → reconstructs exact state with mathematical certainty”**  |  **Mostly good recovery engineering, wording too strong.** Sequence/revision validation and fsync are real. But recovery accuracy is bounded by what was durably recorded before failure, filesystem semantics, and whether external side effects occurred between execution and event persistence. “Fail-closed deterministic reconstruction of persisted canonical state” would be accurate.  | 
|  **Worker cannot access host/vault/Docker socket**  |  **Substantially implemented.** The Docker adapter resolves workspace paths, rejects vault/Obsidian/.env/Docker socket mounts, uses UID 10001, read-only rootfs, `--cap-drop ALL`, memory/CPU/PID limits, and only mounts the workspace. This part is stronger than I expected.  | 
|  **Worker cannot reach cloud metadata/internal infrastructure**  |  **Not actually guaranteed. Important discrepancy.** `onma_provider.py` / endpoint policy protects requests routed through the ONMA provider client, including redirect revalidation. But `DockerCliBackend.create_and_start()` sets **no network policy**. A worker command can use another HTTP client, `curl`, Python sockets, etc. The container also does not currently specify `--security-opt no-new-privileges`. `docs/SECURITY.md` correctly says network namespace isolation is still planned, while the audit speaks as though the protection already exists.  | 
|  **Sandbox meets the declared security model**  |  **Partially.** UID, cap drop, read-only root, CPU/memory/PID bounds and workspace mount controls exist. The security contract additionally requires `no-new-privileges`, disk limits, and constrained networking. I did not find those enforced by the current Docker CLI launch.  | 
|  **“master pause switch immediately halts all active and pending workers”**  |  **Incorrect as written.** `EmployeeLifecycleManager.pause_company()` writes the company’s paused state and projections. I found no runtime termination in that method. It is a governance-state brake, not currently an emergency process/container kill switch. This wording should be corrected until pause is wired to execution/container cancellation.  | 
|  **Pinned worker container image**  |  **Confirmed.** The worker Dockerfile uses a digest-pinned `python:3.11.9-slim-bookworm` base and switches to UID/GID 10001.  | 
|  **Docker preview/reconciliation/recovery implemented**  |  **Confirmed at code level.** The plan/apply abstraction and recovery mechanisms exist, including residual/failure handling. The remaining distinction is whether they have been exercised against a real Docker daemon under the complete product loop.  | 
|  **Provider clients + SSRF redirect protections implemented**  |  **Confirmed at library level.** There are OpenAI/Anthropic-compatible paths and tests for metadata URLs/redirects. The audit should clarify that this secures the **provider transport**, not arbitrary network activity from the worker.  | 
|  **Credential isolation implemented**  |  **Reasonably supported, but not production-complete.** The resolver deliberately builds an environment containing one provider credential and strips competing keys. `docs/SECURITY.md` is more candid than the audit: the production credential backend is still undecided and OS-backed secret-store packaging is planned.  | 
|  **“7-tab interface”**  |  **Factually stale.** Current `plugins/onma-headquarters/main.js` declares **nine** pages: Overview, Lead, Plan, Team, Work, Approvals, Knowledge, Files, System.  | 
|  **204 Python + 26 Node tests, all passing**  |  **Test-count claim is repeated throughout the current docs, but I would not call it independently verified from GitHub alone.** I found the suites and `scripts/run_tests.sh`, but no checked-in GitHub Actions workflow via repository code search and I cannot execute this private repo through the GitHub connector. So I can verify the test corpus exists, not independently certify the latest commit currently passes 230/230.  | 
|  **First complete product loop**  |  **Correctly described elsewhere as not yet proven.** `docs/FIRST_LOOP_RUNBOOK.md` explicitly says **“prepared, not yet executed.”** This is the biggest reason I would not yet describe the whole control plane as “fully verified.”  | 
|  **“establishes real companies”**  |  **Unsupported / misleading.** ONMA creates canonical company entities inside its governance model. I found no incorporation, tax-registration, banking, legal-entity filing, registered-agent, or equivalent machinery. It models and operates an autonomous-company control plane; it does not presently “establish real companies” in the legal sense.  | 
The two documents are actually arguing with each other in places. `docs/SECURITY.md` and `FIRST_LOOP_RUNBOOK.md` are much more disciplined and candid about the remaining proof boundary than the new audit is.

The September 30 audit commit is [`23f5e127`](https://github.com/frostmute/ONMA/commit/23f5e127192f4dd383700af4ccaf46272ad57a74)⁠![](file:///Attachment.png), and the large implementation commit immediately preceding it is [`da633c56`](https://github.com/frostmute/ONMA/commit/da633c5690936afb8a197662820f2e8d24979c69)⁠![](file:///Attachment.png).

---

# **The architectural parts I particularly like**

The **canonical-authority boundary** is probably the best decision in the project.

Obsidian is explicitly a control/display surface rather than truth. Worker artifacts are proposals rather than canonical memory. Agent Fleet can remain the conversational/runtime layer without automatically becoming ONMA authority. That separation prevents an enormous class of “Markdown became production state because an LLM edited it” problems.

The **Blueprint → Blueprint Version → Tenure** model is also genuinely useful rather than theatrical HR metaphor. It creates provenance around *who/what an agent was configured to be for a particular assignment*. If ONMA later needs to answer “which policy/system prompt/tool profile produced this artifact?” the primitives are already there.

The **command + expected revision + idempotent command ID + event** arrangement is a solid local-control-plane foundation. That is much closer to infrastructure software than to a typical agent orchestration demo.

And the **desired state / observed state / projection** distinction is exactly the right language for autonomous systems. You are building something closer to a tiny Kubernetes/control-plane lineage than a “team of AI personas” app.

That distinction matters.

---

## **One architectural concern hiding in plain sight**

ONMA has accumulated **two execution worlds**.

There is the governed executor/worker protocol world, where tasks run via `onma_executor.py`, bounded subprocess logic, credential resolution and artifact handling.

Then there is `onma_docker.py`, which can reconcile Docker containers.

Those pieces exist, but I would make the next milestone prove that there is exactly **one authoritative execution lifecycle** end to end:

`approved task → run record → credential route → container provision → provider/tool work → result → staged artifact → human approval → canonical import → teardown → terminal run state`

No shadow execution path. No test-only runner that differs from production. No Docker lifecycle that can exist independently of canonical Run records.

Otherwise ONMA risks having excellent individual subsystems with a seam running straight down the middle of the product.

---

# **The new audit’s redundancy argument needs refinement**

I agree with its **conclusion more than its reasoning**.

ONMA is not redundant with LangGraph/AutoGen/etc. But saying ordinary frameworks simply lack governance is becoming less defensible. Current Microsoft tooling explicitly documents human approval, checkpointing/resumability, capability governance, cost/token budgets, intent-based authorization and policy workflows.

So I would **not** position ONMA as:

“Nobody else does governance.”

That moat is shrinking.

The stronger positioning is:

**ONMA makes governance, durable organizational state, authorization, employee identity/tenure, budgets, execution isolation, artifact provenance and human authority the primary system, while treating whichever AI runtime happens to execute work as replaceable infrastructure.**

That is much harder to dismiss.

Agent frameworks usually start with *“how do agents collaborate and perform work?”*

ONMA starts with *“under whose authority did this work happen, against which approved state, using which identity/capabilities/budget, and what became canonical afterward?”*

Those are different centers of gravity.

I think **that is the project**.

---

# **A subtle documentation problem**

You currently have stale/generated repository content capable of telling contradictory stories.

For example, `ONMA_VAULT/wiki/onma-worker-lifecycle.md` still says:

“Planned, not active… There is no worker image, task entrypoint, Docker adapter, provider client…”

That was once correct and is now obviously wrong.

This is particularly dangerous for an AI-oriented repo because future agents will retrieve stale assertions and confidently “discover” that features don’t exist.

I would treat documentation drift as a **data-integrity bug**, not housekeeping.

Generated wiki projections should visibly carry:

`source revision / generated_at / validity / superseded_by`

or be regenerated as part of the same acceptance gate that changes component status.

The irony is delightful in a very engineering way: ONMA has excellent canonical-state discipline for companies, while its own documentation currently has split-brain state. 🧩

---

# **What I recommend doing next**

I would **not start Phase 6 connectors or Phase 7 collaboration yet**. The next phase should be a dedicated **Proof & Hardening milestone**, and I would make it brutally narrow:

1. **Run the existing First Complete Product Loop unchanged.** Do it against the real Docker backend and a real provider, not mocks. Preserve every artifact from the run: events, snapshots, run record, Docker observations, provider metrics, staged artifact, approval, teardown state.
2. **Turn that loop into an executable acceptance harness.** The human approval can remain human, but everything observable around it should be machine-asserted. Afterward you should be able to produce a proof bundle saying “these invariants actually held.”
3. **Close the container-security delta before unattended operation:** `no-new-privileges`, explicit provider/network egress policy, DNS/redirect considerations outside the provider library, and a defensible disk/write quota story.
4. **Make Pause a real emergency stop.** A company pause should stop provisioning, cancel pending starts, terminate in-flight worker processes/containers, record terminal/cancel events, and prove the kill happened at the OS/container level.
5. **Separate integrity terminology.** Keep “append-only event journal” for the present system. If you genuinely want “tamper-evident,” add chained event hashes/HMACs and verify the chain on recovery. Reserve “tamper-proof/unalterable” for a much stronger trust model.
6. **Add CI immediately.** Run Python tests, Node tests, planner/compiler smoke tests, and ideally Docker-backed security smoke tests. Then `204 + 26 passing` becomes evidence attached to each commit rather than prose copied between documents.
7. **Regenerate or quarantine stale wiki documentation.** There should be one machine-discernible current architectural truth.
8. **Rewrite** **`PROJECT_AUDIT_AND_REVIEW.md`****after that evidence exists.** Preserve the architecture tour, which is useful, but label claims as **Implemented**, **Unit-verified**, **Integration-verified**, **Live-verified**, or **Planned**. That one vocabulary change would make the document dramatically more trustworthy.

⠀
---

## **Where I think the project actually stands**

If I were writing the status line myself, I would use:

**ONMA is a substantially implemented local-first governance control plane for autonomous AI workers. Its canonical state, approval, lifecycle, isolation, provider, budget, artifact and operator-control subsystems are implemented and extensively unit-tested. The remaining critical gate is live end-to-end verification and completion of the production isolation/security envelope before unattended operation.**

That is less grandiose than the current audit, but paradoxically **more impressive**, because it tells me exactly where the steel has actually been load-tested.

I would keep building ONMA. The architecture has a legitimate reason to exist. I would just make the next milestone **evidence, not features**. Once one real task can go from intent to isolated execution to approved canonical artifact, survive restart, respect budget, leak no credential, and leave no worker behind, you have something qualitatively different from a collection of well-designed modules. You have a proven control plane. 