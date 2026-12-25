**Verdict:** the host-side control plane is solid and well tested. The audit overstates the worker isolation and execution layer, which is the part that justifies ONMA existing, and it reads more like marketing than an audit. A fair status is “host state machine implemented; isolated LLM execution scaffolded”.

**What checks out**

* The 230-test count is exact: 204 Python and 26 Node, all passing.
* Peer-UID checks and 0o600 permissions on the socket are real, and the event log is append-only with fsync.
* Artifact import validates containment and checksums, then replaces atomically (`onma_artifact_import.py`). This is the best-built part.
* A secret scan found nothing except test fixtures.
**Discrepancies between the audit and the code**

1. **Workers aren’t in containers.** `WorkerRunner.execute` runs `subprocess.Popen` on the host (`onma_worker_runner.py:398`). `DockerAdapter.create_and_start` is only reached through reconcile/`--recover`. `docker run` has no `--network` or `no-new-privileges` flag (`onma_docker.py:268-286`). SECURITY.md itself says “host process isolation” and lists network isolation as planned.
2. **No real LLM run is possible yet.** `get_provider_client` and the provider clients have zero non-test callers. The default worker command is a print stub, and the container entrypoint emits a smoke file. Prerequisite #1 of your own runbook (“real execution exists”) is unmet.
3. **“Only one credential” is false.** `build_isolated_environment` (`onma_worker_protocol.py:493`) strips 4 named keys and passes the rest of `os.environ` through. With no route, the full host env goes through (`onma_worker_runner.py:345`). That’s a denylist, so AWS keys, `GITHUB_TOKEN`, and `SSH_AUTH_SOCK` all leak.
4. **“Can’t reach metadata IPs” is false.** The SSRF check validates the configured endpoint URL. It doesn’t restrict container egress, and Phase 5 of the audit itself lists network containment as future work.
5. **“Unalterable / mathematical certainty” is overstated.**

   * There’s no hash chain, and the snapshot checksum sits next to the data it protects, so it catches corruption but not tampering.
   * There’s no file lock, so single-writer is a convention.
   * A torn final line, the classic power-loss case, makes startup fail closed with no tail repair (`onma_store.py:935-966`; a test asserts this).
6. **“Real-time dated pricing” is a static table** of 2024-era models. Unknown or current models fall back to $3/$15 per million tokens, so Opus-class spend is under-counted and budgets under-enforce.
7. **Peer auth fails open off Linux.** `get_peer_uid` returns None and the check is skipped (`onma_ipc.py:80-90, 218-219`).
8. **The plugin has 9 pages, not 7.** Plan and Knowledge are missing from the audit.
9. **The Agent Fleet contrast is a strawman.** Its README documents permission modes, deny rules, `--max-budget-usd`/`--max-turns` (advisory), abort, and cost ledgers. ONMA’s real differentiators are container isolation, single-route credentials, external canonical state, and validated import, and 1 to 3 above are exactly the ones not built.

⠀
**Internal doc conflicts**

* TODO marks the Phase 3 gate “Achieved (one real isolated worker run)” while the first loop is “prepared, not executed”.
* AGENTS.md still says pinned images are planned.
* The Docker gate says “against a disposable daemon”, but tests use only `MockDockerDaemon`.
* The suite fails 17 tests when run as root, and this isn’t documented.
**Recommendations, in order**

1. Fix the audit and the TODO gates first: use Implemented/Scaffolded/Planned honestly, and drop “tamper-proof”, “unalterable”, and “real-time”.
2. Route execution through Docker: an allowlist env, an egress-restricted network, `--security-opt no-new-privileges`, and `--tmpfs /tmp`. Better still, keep the API key on the host and have workers call a host-side proxy.
3. Wire a real worker harness to the provider client.
4. Store: add an `flock` lock, repair only a torn final line (with a backup and a logged event), and add a `prev_hash` chain if you want to claim tamper-evidence.
5. Make IPC fail closed, and put the socket in a 0700 directory.
6. Make pricing config-driven, and refuse or use a conservative maximum for unknown models.
7. Make the tests UID-independent, add a `skipUnless(docker)` integration test, and add minimal CI.
8. Only then run the first-loop runbook three times.

⠀
**Limits of this review:** the zip has no `.git`, so I couldn’t verify the “76 → 230 tests” history. I had no Docker daemon or registry access, so the image digest and build are unverified. I didn’t run the plugin in Obsidian. I skimmed governance, team-lead, and lifecycle code rather than reading it line by line.

I can turn this into a corrected `PROJECT_AUDIT_AND_REVIEW.md` if you’d like.