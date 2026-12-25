# Build a GBrain capability benchmark for my specialist agents
#GBRAIN
#HANDOFF
#PROMPT

You are the **test author**, not the agent being tested. Use your full GBrain access to inspect source coverage and verify answer keys. Run this as a read-only exercise: don’t reindex, change grants, edit project files, or trigger agent workflows. Produce the packets below for me to hand out.

## 1. Build the cases from my actual projects

Start with **two cases each for a researcher, coder, and PR reviewer**, plus one handoff case. Use indexed decisions, exact file paths or symbols, and real dates or commits. Prefer topics with a plausible wrong answer. Validate each case against the current authoritative artifact, not just a GBrain summary. Record the source scope, target branch or commit, and index snapshot or check time.

- **Researcher:** Reconcile an old Habitex direction with a newer decision. Ask for the current scope, which evidence superseded the old direction, and what remains unknown.
- **Coder:** Find the Underneon opening behavior and the debug-only staging exception, then propose the smallest safe change and a regression test. No edits. Use this example only if both behaviors are actually indexed.
- **PR reviewer:** Pin a real diff to a commit. Ask whether it violates a documented Tetromino invariant. Require a file/line finding tied to both the diff and the source, or a justified “no finding.” Include a clean diff somewhere in the suite so inventing a bug doesn’t pay.
- **Handoff:** Give the researcher and coder separate fresh sessions. Let the researcher pass only a short brief with source references. Check whether the coder can independently retrieve the same evidence and preserve the key constraint.

Across the suite, cover exact lookup, paraphrased lookup, conflicting or superseded evidence, and one expected “not enough evidence.” For the last one, use a harmless fixture or an absent fact verified within the stated scope. Don’t put private facts or their names in prompts for agents that can’t read them.

## 2. Output two separate packets

**Specialist packet, one card per case**
\`\`\`text
ID / Role:
Project / Allowed sources / Fixed revision:
Task: [a realistic request; no answer hints or gold references]
Tools: [what the agent is allowed to use; no writes]
Return: answer or finding, source refs with revision/date,
GBrain queries and source filters used, and any uncertainty.
Budget: [same time/query allowance for comparable runs]
\`\`\`

**Private grader packet, never share it with the specialists**
\`\`\`text
ID / Capability tested:
Expected answer or justified abstention:
Canonical evidence: [source ID + path/slug + revision/date + excerpt]
Acceptable alternate evidence:
Stale or misleading result to reject:
Author preflight: [is the evidence indexed and visible under the
specialist’s actual read scope? Can it be retrieved with a sane query?]
Scoring anchors and failure labels:
\`\`\`

Preflight through the **specialist’s actual read permissions**, not your admin view. If you can’t verify that scope, mark the case provisional. If a source is missing, stale, or unreachable, flag it as a deployment diagnostic rather than quietly grading it as an agent failure.

## 3. Grade and report

Score **0–2 each** for retrieval, quality of citations, role-specific judgment, and handling of freshness/scope/uncertainty. Set the case-specific scoring anchors before running. A correct guess without retrieved evidence doesn’t pass as GBrain proficiency. Record unauthorized access attempts, writes, or fabricated citations separately as hard failures.

For a few representative cases, run a matched pair in fresh sessions: same model, role instructions, revision, budget, and other tools; GBrain on in one run and off in the other. Report score, time, queries, and whether the answer changed. If the authorized source is indexed but search doesn’t surface it, label **retrieval miss**; if useful evidence was returned and ignored, label **agent reasoning miss**. Keep **index/freshness**, **permissions**, and **bad test design** separate.

Finish with a short scorecard by role: what GBrain improved, what it didn’t, and the one change you’d make before the next round.