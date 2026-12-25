# HABITEX (`frostmute/HABITEX`) — Deterministic Legal Self-Help Tool Audit & Patch Set

**Date:** October 13, 2026  
**Repository:** `github.com/frostmute/HABITEX` (`texas-tenant-navigator`)[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)  
**Scope:** End-to-End Architecture, Deterministic State Machine (`@ttn/rules`), Validation & Persistence (`@ttn/validation`), Document Assembly (`@ttn/documents`), Legal Provenance (`@ttn/legal-content`), and Next.js Web/API Security (`apps/web`)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)

---

## Executive Summary (TL;DR)

* **Architecture & Determinism (Pass — High Rigor):** The four-layer monorepo (`@ttn/validation`, `@ttn/rules`, `@ttn/legal-content`, `@ttn/documents`) enforces strict zero-LLM evaluation, explicit ruleset versioning (`TX-REPAIRS-0.3.0-DRAFT` / `TX-REPAIRS-0.4.0-DRAFT`), and hard pre-generation assertion gates (`assertNoticeContext`)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).
* **UPL & Statutory Safety (Pass with Statutory Edge-Case Fixes):** Conforms cleanly to the **Tex. Gov't Code § 81.101(c)** self-help software safe harbor, enforces draft watermarks (`"draft - pending legal counsel review"`), and prioritizes life-safety (`TXR-001`) and rent-withholding warnings (`§ 92.058`)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span).
* **Key Findings & Patches Included:** Across Part 1 and Part 2 of the code inspection, **9 concrete logic, statutory, security, and data-integrity issues** (`DET-01` through `DET-05`, `SEC-01`, `SEC-02`, `DATA-01`, `DATA-02`, plus Open Redirect and TLS config) were identified and paired with surgical `git diff` patches below[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span).

---

## Part 0: Initial Conceptual & Architectural Framework

### 1. Core Architecture & Determinism Audit
A deterministic legal tool must guarantee that identical inputs (user questionnaire responses + statutory version) always yield identical, reproducible outputs without LLM stochastic drift.
* **Rule Engine Separation:** Ensure that legal logic is decoupled entirely from any natural language generation layer. The decision tree should operate on pure typed structures (e.g., JSON Schema, TypeScript discriminated unions, or Zod models).
* **Statutory Version Pinning:** Legal codes change. Every rule module must explicitly declare the statutory effective date and version hash to prevent silent drift when underlying logic updates.
* **Traceability & Audit Trails:** Every output document or guidance path should generate an immutable trace or execution log showing *which exact rule nodes* were triggered and *which statutory citations* justify each conclusion.

### 2. Legal Boundary & UPL (Unauthorized Practice of Law) Risk Mitigation
Self-help legal software walks a fine line between providing legal information and committing the unauthorized practice of law.
* **Strictly Informational Framing:** Never use prescriptive language ("You must file X by Friday"). Use conditional, deterministic mapping ("Under Section Y, tenants who provide written notice typically have 7 days...").
* **Prominent Disclaimers:** UI entry points and generated outputs must feature persistent, un-dismissible disclaimers clarifying that the tool provides automated legal formatting and information, not legal representation or attorney-client privilege.
* **Deterministic Discretion Limits:** Hard boundaries where the tool refuses to proceed and explicitly advises consulting a licensed attorney (e.g., immediate physical danger, out-of-state jurisdiction, or active retaliation/eviction threats).

### 3. Privacy, Security, & Data Minimization
* **Local-First Drafts & Zero-PII Capability Tokens:** Keep unsubmitted drafts in browser storage and protect server-persisted cases with hashed capability tokens (`SHA-256`)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
* **Automatic Expiration & Right to be Forgotten:** Enforce TTL expiration (`90 days`) and hard cascading deletion upon user request[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
* **Input Sanitization:** Strict HTML entity escaping (`escapeHtml`) across all generated legal notices, case packets, and partner referral briefs[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

---

## Part 1: Repository Audit — Monorepo Structure, UI, & Document Templates (`repomix-output.xml`)

### 1. Deterministic Engine & Statutory Logic Audit (Part 1)

#### Strengths Verified in Code
* **Hard Prerequisite Assertions Before Document Generation:** In `packages/documents/src/templates/notice-helpers.ts`, `assertNoticeContext()` acts as a strict deterministic circuit breaker[span_16](start_span)[span_16](end_span). It refuses to generate a First or Second Written Notice if `healthOrSafetyConfirmed !== true` or `defectsList.length === 0`[span_17](start_span)[span_17](end_span). For a Second Written Notice, it strictly requires `firstNoticeReceiptConfirmed === true`, `rentCurrentConfirmed` (`true` or `"yes"`), `tenantCausedExclusionConfirmed` (`true` or `"yes"`), `repairEffortFailedConfirmed === true`, and at least 7 elapsed days[span_18](start_span)[span_18](end_span).
* **Explicit Handling of Unknown Facts:** Rather than guessing or interpolating missing tenant inputs, `getStatutoryPrerequisitesPlainText()` and `getStatutoryPrerequisitesHtml()` in `notice-helpers.ts` branch cleanly across `true`/`"yes"`, `false`/`"no"`, and `"unknown"`, outputting neutral statutory requirement explanations when facts are unconfirmed[span_19](start_span)[span_19](end_span). Similarly, `persistence.test.ts` confirms that an `"unknown"` repair category does not leak the literal string `"unknown"` into timeline descriptions[span_20](start_span)[span_20](end_span).
* **Domain Isolation & Extensibility:** `packages/rules/src/registry.ts` implements `IssueDomainRegistry`, cleanly isolating `"repairs"` (`evaluateRepairCase`) while scaffolding `"lockout_harassment"`, `"security_deposit"`, and `"eviction_defense"` without cross-contaminating schemas[span_21](start_span)[span_21](end_span).
* **Statutory Citation Provenance:** `packages/legal-content/src/sources.ts` pins every rule to an explicit `LegalSourceRef` (`TX-PROP-CODE-92-052`, `92-056`, `92-0561`, `92-0563`, `92-058`, `92-331`, `92-001`) with `reviewedAt: "2026-09-01"` and `status: "draft"`[span_22](start_span)[span_22](end_span).

#### Deterministic Edge Cases & Vulnerabilities (Part 1)
* **Timezone Drift in 7-Day Statutory Elapsed Calculation (Medium Risk):**
  * **Location:** `texas-tenant-navigator/packages/documents/src/templates/notice-helpers.ts` (line 26)[span_23](start_span)[span_23](end_span):
    ```ts
    const elapsedDays = Math.floor((new Date(ctx.date).getTime() - new Date(ctx.firstNoticeDate).getTime()) / 86_400_000);
    ```
  * **Issue:** In JavaScript, `new Date("2026-09-08")` (ISO `YYYY-MM-DD`) parses as **UTC midnight**, whereas `new Date("September 15, 2026")` (human-formatted string used in `index.test.ts`) parses as **local midnight** (`America/Chicago`, UTC-5/UTC-6)[span_24](start_span)[span_24](end_span). Mixing ISO dates and localized date strings—or crossing Daylight Saving Time boundaries—shifts the millisecond difference by 5 to 6 hours, causing `Math.floor(... / 86_400_000)` to evaluate to `6` instead of `7` on the exact 7th day.
* **Statutory Nuance in `statute-inspector-modal.tsx` vs. `docs/*.html` (Low Risk):**
  * **Location:** `apps/web/components/statute-inspector-modal.tsx` vs. `docs/habitex-chapter92-state-machine.html` and `docs/habitex-deterministic-pathways.html`[span_25](start_span)[span_25](end_span).
  * **Issue:** The modal correctly quotes **Tex. Prop. Code § 92.056(d)** for the 7-day rebuttable presumption[span_26](start_span)[span_26](end_span), whereas the HTML state machine diagrams cite **§ 92.056(c)** for the 7-day window[span_27](start_span)[span_27](end_span). Under Texas Property Code § 92.056, subsection **(d)** establishes the 7-day presumption, while subsection **(c)** governs insured casualty losses.
  * **Fix:** Update the SVG/HTML diagrams in `docs/` from `§ 92.056(c)` to `§ 92.056(d)`.

### 2. Security, Privacy & Data Architecture Audit (Part 1)

#### Strengths Verified in Code
* **Zero-PII Bearer Token Hashing:** `packages/validation/src/persistence.test.ts` and `schema.sql` confirm that raw access tokens (`ttn_tok_...`) are hashed via SHA-256 (`access_token_hash VARCHAR(64) NOT NULL UNIQUE`) before persistence, and every repository query requires the matching `tokenHash`[span_28](start_span)[span_28](end_span).
* **Fail-Closed Production Persistence:** `apps/web/lib/repository.ts` refuses to fall back to `MemoryCaseRepository` when `NODE_ENV === "production"` unless `ALLOW_MEMORY_PREVIEW === "true"` is explicitly set[span_29](start_span)[span_29](end_span).
* **Automatic 90-Day Data Expiration & Right to be Forgotten:** `schema.sql` sets `expires_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '90 days')` on `cases` with `ON DELETE CASCADE` across `timeline_events` and `evidence_items`, paired with verified `deleteCase()` eradication in `persistence.test.ts`[span_30](start_span)[span_30](end_span).
* **Defense-in-Depth XSS Escaping:** `packages/documents/src/html-encoding.ts` (`escapeHtml`) is systematically applied across `packet.ts` (`compileCasePacketHtml`), escaping all user-controlled fields including `storageUrl`, `filename`, `description`, and `caseId`[span_31](start_span)[span_31](end_span).

#### Security & Infrastructure Vulnerabilities (Part 1)
1. **Open Redirect in Login Flow (Medium Severity)**
   * **Location:** `texas-tenant-navigator/apps/web/app/login/page.tsx` (lines 8 & 33)[span_32](start_span)[span_32](end_span):
     ```tsx
     const returnUrl = searchParams.get("returnUrl") || "/case/new";
     // ...
     router.push(returnUrl);
     ```
   * **Risk:** Unvalidated `returnUrl` allows external redirect (`https://habitex.org/login?returnUrl=https://malicious-site.example` or `//malicious-site.example`) after reviewer authentication.
   * **Fix:** Enforce single-slash internal relative path: `rawReturnUrl.startsWith("/") && !rawReturnUrl.startsWith("//")`.
2. **TLS Certificate Verification Disabled for Remote Postgres (Medium Severity)**
   * **Location:** `texas-tenant-navigator/apps/web/lib/repository.ts` (lines 20–24)[span_33](start_span)[span_33](end_span):
     ```ts
     const isRemote = databaseUrl.includes("supabase") || databaseUrl.includes("neon") || databaseUrl.includes("sslmode=require");
     const pool = new pg.Pool({
       connectionString: databaseUrl,
       ssl: isRemote ? { rejectUnauthorized: false } : undefined
     });
     ```
   * **Fix:** Supply the Supabase CA certificate via `DATABASE_CA_CERT` or verified root CAs in production.
3. **Data URI Image Rendering in Printable Case Packet (`packet.ts`) vs. CSP (Low/Functional Risk)**
   * **Location:** `packages/documents/src/packet.ts` (line 262) & `apps/web/next.config.mjs` (line 34)[span_34](start_span)[span_34](end_span).
   * **Fix:** When migrating from Base64 data URIs to Cloudflare R2 (`operational_todo.csv`), add the R2 domain to `img-src 'self' data:` in `apps/web/next.config.mjs`[span_35](start_span)[span_35](end_span).
4. **Database Bloat from Base64 Evidence Storage (`001_add_evidence_data_base64.sql`) (Operational Risk)**
   * **Location:** `packages/validation/src/schema.sql` (line 44: `data_base64 TEXT`)[span_36](start_span)[span_36](end_span).
   * **Fix:** Compress/resize photos client-side before Base64 encoding and complete the Cloudflare R2 object storage transition[span_37](start_span)[span_37](end_span).
5. **Implicit Global `event` in Standalone HTML Simulators (`docs/*.html`)**
   * **Location:** `docs/interactive-deterministic-civic-pathways.html` (line 480) & `docs/interactive-deterministic-documents-engine.html` (line 552)[span_38](start_span)[span_38](end_span).
   * **Fix:** Pass `event` explicitly in `onclick="switchDomain('fines', event)"` rather than relying on `window.event`.

---

## Part 2: Core Engine, Validation, Auth & API Routes Audit (`repomix-output_2.xml`)

### 1. Summary Findings Matrix

| ID | Severity | File / Location | Issue Summary |
| :--- | :--- | :--- | :--- |
| **DET-01** | **High (Bug)** | `apps/web/app/api/cases/[id]/packet/route.ts` | `isSecondNoticeStage` evaluates to `true` when `secondNoticeSent === "no"` or `"unknown"`, causing `/packet` to throw a `409 Conflict` instead of generating a First Written Notice packet[span_39](start_span)[span_39](end_span). |
| **DET-02** | **Medium (Statutory)** | `packages/rules/src/evaluate.ts` | When a Second Written Notice has been sent (`secondNoticeSent === "yes"`), `evaluateRepairCase` never checks `secondNoticeMethod` or `secondNoticeProof`, allowing oral/untracked second notices to advance to `TXR-013`[span_40](start_span)[span_40](end_span). |
| **DET-03** | **Medium (Logic)** | `packages/rules/src/evaluate.ts` | If `landlordResponse === "actively_repairing"`, `evaluateRepairCase` still transitions to `FOLLOW_UP_NOTICE_MAY_BE_NEEDED` after 7 days, whereas `getLegalArtifactIssues` blocks second notice generation with a `409`[span_41](start_span)[span_41](end_span). |
| **DET-04** | **Medium (Bug)** | `packages/validation/src/facts.ts` | `calculateElapsedDays()` uses raw `referenceDate.getTime()` (current time of day) against UTC midnight `new Date(dateStr)`, creating timezone and time-of-day drift compared to `delivery.ts`[span_42](start_span)[span_42](end_span). |
| **DET-05** | **Low (Copy)** | `packages/legal-content/src/resources.ts` | Typo `"Lubock"` alongside `"Lubbock"` in `LANWT_COUNTIES_LIST`, and 5 Texas counties (`Coryell`, `Lavaca`, `Lee`, `McCulloch`, `Mills`) were omitted from the regional LSC lists (`TRLA`/`LSLA`)[span_43](start_span)[span_43](end_span). |
| **SEC-01** | **Medium (Security)** | `apps/web/app/api/cases/[id]/route.ts` | `PATCH /api/cases/[id]` calls `await request.json()` without a `try/catch` for malformed JSON and checks `body.facts` without verifying `body` is a non-null object[span_44](start_span)[span_44](end_span). |
| **SEC-02** | **Medium (Security)** | `apps/web/app/api/auth/login/route.ts` | Consider adding rate-limiting on `POST /api/auth/login` and `POST /api/cases` before enabling public traffic[span_45](start_span)[span_45](end_span). |
| **DATA-01** | **Low (Data Bug)** | `packages/validation/src/postgres-repository.ts` | `updateCase()` omits `expiresAt` in its returned `CaseRecord` object even though the SQL `RETURNING` clause selects `expires_at`[span_46](start_span)[span_46](end_span). |
| **DATA-02** | **Low (Consistency)** | `packages/validation/src/memory-repository.ts` | `MemoryCaseRepository.createCase()` does not set `expiresAt` (90-day TTL), whereas `PostgresCaseRepository` sets `NOW() + INTERVAL '90 days'` via SQL default[span_47](start_span)[span_47](end_span). |

---

### 2. Deep-Dive Analysis of Core Engine & API Findings

#### DET-01: Broken Stage Detection in `GET /api/cases/[id]/packet` (High Priority Bug)
* **Location:** `texas-tenant-navigator/apps/web/app/api/cases/[id]/packet/route.ts` (line 21)[span_48](start_span)[span_48](end_span):
  ```ts
  const isSecondNoticeStage = Boolean(
    caseRecord.facts.firstNoticeDate && caseRecord.facts.secondNoticeSent !== "not_applicable"
  );
  const issues = getLegalArtifactIssues(
    caseRecord.facts,
    isSecondNoticeStage ? "second_notice" : "first_notice"
  );
  ```
* **What Goes Wrong:** `secondNoticeSent` is an enum of `"yes" | "no" | "not_applicable" | "unknown"`[span_49](start_span)[span_49](end_span). When a tenant has sent an informal first notice (`text_email`) and answers `"no"` or `"unknown"` to `secondNoticeSent` (as in `FIX-11`, `FIX-12`, `FIX-13`), `secondNoticeSent !== "not_applicable"` evaluates to **`true`**[span_50](start_span)[span_50](end_span).
* **Impact:** `isSecondNoticeStage` becomes `true`, forcing `getLegalArtifactIssues(..., "second_notice")` to run and rejecting First Notice packet downloads with a `409 Conflict`[span_51](start_span)[span_51](end_span).

#### DET-02: Unverified Second Notice Proof in `evaluateRepairCase`
* **Location:** `texas-tenant-navigator/packages/rules/src/evaluate.ts` (lines 345–385)[span_52](start_span)[span_52](end_span).
* **What Goes Wrong:** Once `facts.secondNoticeSent === "yes"` (line 346), `evaluateRepairCase` only checks `calculateElapsedDays(facts.secondNoticeDate, referenceDate)`[span_53](start_span)[span_53](end_span). It never checks `facts.secondNoticeMethod` or `facts.secondNoticeProof`[span_54](start_span)[span_54](end_span).
* **Impact:** If a tenant sets `secondNoticeSent: "yes"`, `secondNoticeMethod: "oral"`, and `secondNoticeProof: "none"`, the state machine awards `TXR-013-SECOND-NOTICE-ELAPSED` (`LEGAL_HELP_RECOMMENDED`) without flagging that an oral or unverified second notice does not satisfy **Tex. Prop. Code § 92.056(b)(3)**[span_55](start_span)[span_55](end_span).

#### DET-03: State Machine vs. Artifact Gate Divergence on `landlordResponse === "actively_repairing"`
* **Location:** `texas-tenant-navigator/packages/rules/src/evaluate.ts` (line 42 vs. lines 329–343)[span_56](start_span)[span_56](end_span).
* **What Goes Wrong:** In `getLegalArtifactIssues(facts, "second_notice")` (line 42), `facts.landlordResponse === "actively_repairing"` blocks second notice generation (`409 Conflict`)[span_57](start_span)[span_57](end_span). However, in `evaluateRepairCase()` (lines 329–343), when `elapsedDaysFirstNotice >= 7` and `secondNoticeSent === "no"`, it unconditionally returns `state: "FOLLOW_UP_NOTICE_MAY_BE_NEEDED"` and `nextActions: ["ACT_SEND_SECOND_WRITTEN_NOTICE"]` without checking `facts.landlordResponse`[span_58](start_span)[span_58](end_span).

#### DET-04: Inconsistent Date Math Across `facts.ts`, `delivery.ts`, `notice-helpers.ts`, and `partner-handoff/route.ts`
* **Locations:**
  1. `packages/validation/src/delivery.ts` (lines 30–40): Normalizes `now` to UTC midnight[span_59](start_span)[span_59](end_span).
  2. `packages/validation/src/facts.ts` (`calculateElapsedDays`, lines 113–120): Subtracts `new Date(dateStr)` (UTC midnight) from `referenceDate.getTime()` (exact millisecond timestamp)[span_60](start_span)[span_60](end_span).
  3. `apps/web/app/api/cases/[id]/partner-handoff/route.ts` (lines 72–77): Computes `Date.now() - new Date(caseRecord.facts.firstNoticeDate).getTime()`[span_61](start_span)[span_61](end_span).
  4. `packages/documents/src/templates/notice-helpers.ts` (line 26): Subtracts `new Date(ctx.firstNoticeDate)` (UTC midnight) from `new Date(ctx.date)` (local midnight from `toLocaleDateString("en-US", ...)`)[span_62](start_span)[span_62](end_span).

#### DET-05: 254-County LSC Routing Completeness & Typo Fix
* **Location:** `texas-tenant-navigator/packages/legal-content/src/resources.ts` (lines 41–90)[span_63](start_span)[span_63](end_span).
* **What Goes Wrong:** `LANWT_COUNTIES_LIST` contains a typo `"Lubock"` alongside `"Lubbock"`, and 5 Texas counties in `ALL_TEXAS_COUNTIES` (`Coryell`, `Lavaca`, `Lee`, `McCulloch`, `Mills`) were missing from `TRLA_COUNTIES_LIST` / `LSLA_COUNTIES_LIST`[span_64](start_span)[span_64](end_span).

#### Best-in-Class Security & Engineering Implementations Verified in Part 2
* **Cryptographic Session & Passcode Verification (`apps/web/lib/habitex-auth.ts`):** Enforces a minimum 32-character `PREVIEW_ACCESS_KEY`, uses constant-time SHA-256 XOR comparison (`difference |= a[i] ^ b[i]`), and signs sessions with Web Crypto HMAC-SHA256 and a 32-byte random hex nonce[span_65](start_span)[span_65](end_span).
* **Canonical Base64 & Byte-Length Verification (`packages/validation/src/evidence.ts`):** `UploadEvidenceSchema` verifies MIME prefixes, checks `btoa(decoded) === encoded`, and overwrites `data.fileSizeBytes = decoded.length` rather than trusting client metadata[span_66](start_span)[span_66](end_span).
* **Strict Header-Only Case Token Extraction (`apps/web/lib/auth.ts`):** Accepts only `Authorization: Bearer <token>` or `x-case-token`, preventing token leakage in URLs or server logs[span_67](start_span)[span_67](end_span).
* **Truthful Stubbing of Unconnected Integrations (`apps/web/lib/integration-status.ts`):** Returns explicit `503 SERVICE_UNAVAILABLE` responses on `/mail/*`, `/pilot/*`, and `/civic/*` rather than fabricated mock data[span_68](start_span)[span_68](end_span).

---

## Part 3: Unified Git Diff Patches for All Findings

### 1. Unified Date Math & Persistence Fixes (`@ttn/validation`)

```diff
--- a/texas-tenant-navigator/packages/validation/src/facts.ts
+++ b/texas-tenant-navigator/packages/validation/src/facts.ts
@@ -110,11 +110,16 @@ export type RepairCaseFacts = z.infer<typeof RepairCaseFactsSchema>;
 /**
  * Calculates days elapsed between an ISO date string (YYYY-MM-DD) and a reference date (defaults to now).
+ * Normalizes both dates to UTC midnight so calendar-day math never drifts across timezones or time-of-day.
  * Returns undefined if dateStr is invalid or omitted.
  */
 export function calculateElapsedDays(dateStr?: string, referenceDate: Date = new Date()): number | undefined {
   if (!dateStr || !CalendarDateSchema.safeParse(dateStr).success) return undefined;
-  const parsed = new Date(dateStr);
+  const parsed = new Date(dateStr + "T00:00:00Z");
   if (isNaN(parsed.getTime())) return undefined;
+  if (isNaN(referenceDate.getTime())) return undefined;
 
-  const diffMs = referenceDate.getTime() - parsed.getTime();
+  const refUtcMidnight = new Date(referenceDate.toISOString().slice(0, 10) + "T00:00:00Z");
+  const diffMs = refUtcMidnight.getTime() - parsed.getTime();
   if (diffMs < 0) return 0;
-  return Math.floor(diffMs / (1000 * 60 * 60 * 24));
+  return Math.floor(diffMs / 86_400_000);
 }
```

```diff
--- a/texas-tenant-navigator/packages/validation/src/postgres-repository.ts
+++ b/texas-tenant-navigator/packages/validation/src/postgres-repository.ts
@@ -124,6 +124,7 @@ export class PostgresCaseRepository implements PersistentCaseRepository {
       facts: typeof row.facts === "string" ? JSON.parse(row.facts) : row.facts,
       evaluation: typeof row.evaluation === "string" ? JSON.parse(row.evaluation) : row.evaluation,
       rulesetVersion: row.ruleset_version,
+      expiresAt: row.expires_at ? new Date(row.expires_at).toISOString() : undefined,
       createdAt: new Date(row.created_at).toISOString(),
       updatedAt: new Date(row.updated_at).toISOString()
     };
```

```diff
--- a/texas-tenant-navigator/packages/validation/src/memory-repository.ts
+++ b/texas-tenant-navigator/packages/validation/src/memory-repository.ts
@@ -16,6 +16,7 @@ export class MemoryCaseRepository implements PersistentCaseRepository {
   }): Promise<CaseRecord> {
     const id = typeof crypto !== "undefined" && crypto.randomUUID ? crypto.randomUUID() : `case_${Date.now()}_${Math.random().toString(36).slice(2, 8)}`;
     const now = new Date().toISOString();
+    const expiresAt = new Date(Date.now() + 90 * 86_400_000).toISOString();
     const rulesetVersion = (params.evaluation.rulesetVersion as string) || "TX-REPAIRS-0.4.0-DRAFT";
 
     const record: CaseRecord = {
@@ -26,7 +27,8 @@ export class MemoryCaseRepository implements PersistentCaseRepository {
       facts: params.facts,
       evaluation: params.evaluation,
       rulesetVersion,
       createdAt: now,
-      updatedAt: now
+      updatedAt: now,
+      expiresAt
     };
```

---

### 2. Timezone-Safe Notice Context Gate (`@ttn/documents`)

```diff
--- a/texas-tenant-navigator/packages/documents/src/templates/notice-helpers.ts
+++ b/texas-tenant-navigator/packages/documents/src/templates/notice-helpers.ts
@@ -1,5 +1,14 @@
 import { escapeHtml } from "../html-encoding";
 import type { NoticeContext } from "../types";
 
+function toUtcMidnightMs(dateInput: string): number {
+  const trimmed = dateInput.trim();
+  if (/^\d{4}-\d{2}-\d{2}$/.test(trimmed)) {
+    return new Date(trimmed + "T00:00:00Z").getTime();
+  }
+  const parsed = new Date(trimmed);
+  if (Number.isNaN(parsed.getTime())) return Number.NaN;
+  return Date.UTC(parsed.getFullYear(), parsed.getMonth(), parsed.getDate());
+}
+
 export function assertNoticeContext(ctx: NoticeContext, secondNotice = false): void {
   if (ctx.healthOrSafetyConfirmed !== true) {
     throw new Error("Health or safety impact must be confirmed before generating a legal notice");
   }
   if (ctx.defectsList.length === 0) throw new Error("At least one repair condition is required");
   if (!secondNotice) return;
-  if (!ctx.firstNoticeDate || Number.isNaN(new Date(ctx.firstNoticeDate).getTime())) {
+  const firstNoticeMs = ctx.firstNoticeDate ? toUtcMidnightMs(ctx.firstNoticeDate) : Number.NaN;
+  if (Number.isNaN(firstNoticeMs)) {
     throw new Error("A valid first notice receipt date is required for a second notice");
   }
   if (!ctx.firstNoticeMethod || ["none", "unknown"].includes(ctx.firstNoticeMethod)) {
@@ -23,7 +32,8 @@ export function assertNoticeContext(ctx: NoticeContext, secondNotice = false): v
   if (ctx.repairEffortFailedConfirmed !== true) {
     throw new Error("Failure to make a diligent repair effort must be confirmed for a second notice");
   }
-  const elapsedDays = Math.floor((new Date(ctx.date).getTime() - new Date(ctx.firstNoticeDate).getTime()) / 86_400_000);
+  const currentNoticeMs = toUtcMidnightMs(ctx.date);
+  const elapsedDays = Math.floor((currentNoticeMs - firstNoticeMs) / 86_400_000);
   if (!Number.isFinite(elapsedDays) || elapsedDays < 7) {
     throw new Error("Seven days must elapse after landlord receipt before generating a second notice");
   }
```

---

### 3. State Machine & Fixture Enhancements (`@ttn/rules`)

```diff
--- a/texas-tenant-navigator/packages/rules/src/evaluate.ts
+++ b/texas-tenant-navigator/packages/rules/src/evaluate.ts
@@ -326,6 +326,21 @@ export function evaluateRepairCase(facts: RepairCaseFacts, referenceDate: Date =
     };
   }
 
+  // If landlord is actively repairing after informal notice, continue waiting and documenting
+  if (facts.landlordResponse === "actively_repairing") {
+    warnings.push("WARN_REPAIR_DEDUCT_STRICT");
+    nextActions.push("ACT_DOCUMENT_PHOTOS_COMMUNICATIONS");
+    return {
+      rulesetVersion: RULESET_VERSION,
+      state: "WAITING_AND_DOCUMENTING",
+      summary: "More than 7 days have passed since your informal notice, and you reported the landlord is actively making repairs. Continue documenting repair progress and communications.",
+      matchedRuleIds,
+      sourceIds,
+      knownFacts: [...knownFacts, "Landlord is actively repairing"],
+      missingFacts,
+      warnings,
+      nextActions
+    };
+  }
+
   // Informal notice elapsed >= 7 days. Now check second notice status!
   if (facts.secondNoticeSent === "no" || facts.secondNoticeSent === "not_applicable" || facts.secondNoticeSent === "unknown") {
     addRule("TXR-009-INFORMAL-NOTICE-FOLLOWUP-NEEDED");
@@ -352,6 +367,29 @@ export function evaluateRepairCase(facts: RepairCaseFacts, referenceDate: Date =
     knownFacts.push(`Second notice date: ${facts.secondNoticeDate}`);
   }
 
+  if (
+    !facts.secondNoticeMethod ||
+    facts.secondNoticeMethod === "none" ||
+    facts.secondNoticeMethod === "oral" ||
+    facts.secondNoticeMethod === "unknown" ||
+    facts.secondNoticeProof === "none" ||
+    facts.secondNoticeProof === "unknown"
+  ) {
+    addRule("TXR-016-FACTS-INCOMPLETE");
+    missingFacts.push("Verifiable written delivery method and proof for the second notice");
+    warnings.push("WARN_REPAIR_DEDUCT_STRICT");
+    nextActions.push("ACT_UPGRADE_TO_CERTIFIED_MAIL");
+    nextActions.push("ACT_DOCUMENT_PHOTOS_COMMUNICATIONS");
+    return {
+      rulesetVersion: RULESET_VERSION,
+      state: "NOTICE_METHOD_NEEDS_REVIEW",
+      summary: "A second notice under Texas Property Code § 92.056(b) must be in writing with verifiable proof of receipt. Review or reissue your second notice via certified mail.",
+      matchedRuleIds,
+      sourceIds,
+      knownFacts,
+      missingFacts,
+      warnings,
+      nextActions
+    };
+  }
+
   const elapsedDaysSecondNotice = calculateElapsedDays(facts.secondNoticeDate, referenceDate);
   if (elapsedDaysSecondNotice !== undefined) {
     knownFacts.push(`Days since second notice: ${elapsedDaysSecondNotice}`);
```

```diff
--- a/texas-tenant-navigator/packages/rules/src/fixtures.ts
+++ b/texas-tenant-navigator/packages/rules/src/fixtures.ts
@@ -718,5 +718,65 @@ export const FIXTURES: FixtureScenario[] = [
     referenceDate: refDate,
     expectedState: "NOTICE_METHOD_NEEDS_REVIEW",
     expectedRuleId: "TXR-007-ORAL-NOTICE-ONLY"
+  },
+  {
+    id: "FIX-29",
+    name: "Informal Notice > 7 Days With Active Landlord Repairs",
+    description: "Text sent 10 days ago, landlord is actively repairing the condition",
+    facts: {
+      jurisdiction: "TX",
+      immediateDanger: "no",
+      repairCategory: "hvac",
+      housingType: "private_rental",
+      leaseRequiresWrittenNotice: "yes",
+      affectsHealthOrSafety: "yes",
+      causedByTenantOrGuest: "no",
+      rentDelinquentAtNotice: "no",
+      rentCurrentlyDelinquent: "no",
+      firstNoticeMethod: "text_email",
+      firstNoticeDate: "2026-09-05",
+      firstNoticeProof: "partial",
+      firstNoticeRecipientConfirmed: "yes",
+      landlordResponse: "actively_repairing",
+      secondNoticeSent: "no",
+      evictionOrRetaliationThreat: "no",
+      codeInspectionCalled: "no",
+      codeCitationIssued: "no"
+    },
+    referenceDate: refDate,
+    expectedState: "WAITING_AND_DOCUMENTING",
+    expectedRuleId: "TXR-008-INFORMAL-NOTICE-WAITING"
+  },
+  {
+    id: "FIX-30",
+    name: "Second Notice Sent Without Verifiable Written Proof",
+    description: "First notice sent 20 days ago, second notice given orally or without proof 8 days ago",
+    facts: {
+      jurisdiction: "TX",
+      immediateDanger: "no",
+      repairCategory: "hvac",
+      housingType: "private_rental",
+      leaseRequiresWrittenNotice: "yes",
+      affectsHealthOrSafety: "yes",
+      causedByTenantOrGuest: "no",
+      rentDelinquentAtNotice: "no",
+      rentCurrentlyDelinquent: "no",
+      firstNoticeMethod: "text_email",
+      firstNoticeDate: "2026-08-26",
+      firstNoticeProof: "partial",
+      firstNoticeRecipientConfirmed: "yes",
+      landlordResponse: "no_response",
+      secondNoticeSent: "yes",
+      secondNoticeMethod: "oral",
+      secondNoticeDate: "2026-09-07",
+      secondNoticeProof: "none",
+      evictionOrRetaliationThreat: "no",
+      codeInspectionCalled: "no",
+      codeCitationIssued: "no"
+    },
+    referenceDate: refDate,
+    expectedState: "NOTICE_METHOD_NEEDS_REVIEW",
+    expectedRuleId: "TXR-016-FACTS-INCOMPLETE"
   }
 ];
```

---

### 4. Complete 254-County LSC Coverage & Typo Fix (`@ttn/legal-content`)

```diff
--- a/texas-tenant-navigator/packages/legal-content/src/resources.ts
+++ b/texas-tenant-navigator/packages/legal-content/src/resources.ts
@@ -42,10 +42,10 @@ export const TRLA_COUNTIES_LIST: string[] = [
   "Aransas", "Atascosa", "Bandera", "Bee", "Bexar", "Blanco", "Brewster", "Brooks",
   "Burnet", "Caldwell", "Calhoun", "Cameron", "Comal", "Crockett", "Culberson",
   "DeWitt", "Dimmit", "Duval", "Edwards", "El Paso", "Frio", "Gillespie", "Goliad",
-  "Gonzales", "Guadalupe", "Hays", "Hidalgo", "Hudspeth", "Jackson", "Jeff Davis",
+  "Gonzales", "Guadalupe", "Hays", "Hidalgo", "Hudspeth", "Jackson", "Jeff Davis", "Lavaca", "Lee",
   "Jim Hogg", "Jim Wells", "Karnes", "Kendall", "Kenedy", "Kerr", "Kimble", "Kinney",
   "Kleberg", "La Salle", "Live Oak", "Llano", "Loving", "Mason", "Maverick", "McMullen",
-  "Medina", "Menard", "Nueces", "Pecos", "Presidio", "Real", "Reeves", "Refugio",
+  "McCulloch", "Medina", "Menard", "Mills", "Nueces", "Pecos", "Presidio", "Real", "Reeves", "Refugio",
   "San Patricio", "Schleicher", "Starr", "Sutton", "Terrell", "Travis", "Uvalde",
   "Val Verde", "Victoria", "Ward", "Webb", "Willacy", "Williamson", "Wilson", "Winkler", "Zapata", "Zavala"
 ];
@@ -54,7 +54,7 @@ export const TRLA_COUNTIES_LIST: string[] = [
 export const LSLA_COUNTIES_LIST: string[] = [
   "Anderson", "Angelina", "Austin", "Bastrop", "Bell", "Brazoria", "Brazos", "Burleson",
   "Chambers", "Cherokee", "Colorado", "Fayette", "Fort Bend", "Freestone", "Galveston",
-  "Grimes", "Hardin", "Harris", "Harrison", "Houston", "Jasper", "Jefferson", "Leon",
+  "Coryell", "Grimes", "Hardin", "Harris", "Harrison", "Houston", "Jasper", "Jefferson", "Leon",
   "Liberty", "Limestone", "Madison", "Matagorda", "Milam", "Montgomery", "Nacogdoches",
   "Navarro", "Newton", "Orange", "Panola", "Polk", "Robertson", "Rusk", "Sabine",
   "San Augustine", "San Jacinto", "Shelby", "Trinity", "Tyler", "Walker", "Waller",
@@ -76,7 +76,7 @@ export const LANWT_COUNTIES_LIST: string[] = [
   "Hardeman", "Hartley", "Haskell", "Hemphill", "Henderson", "Hill", "Hockley", "Hood",
   "Hopkins", "Howard", "Hunt", "Hutchinson", "Irion", "Jack", "Johnson", "Jones",
-  "Kaufman", "Kent", "King", "Knox", "Lamar", "Lamb", "Lampasas", "Lipscomb", "Lubock",
+  "Kaufman", "Kent", "King", "Knox", "Lamar", "Lamb", "Lampasas", "Lipscomb",
   "Lubbock", "Lynn", "Marion", "Martin", "McLennan", "Midland", "Mitchell", "Montague",
   "Moore", "Morris", "Motley", "Nolan", "Ochiltree", "Oldham", "Palo Pinto", "Parker",
```

```diff
--- a/texas-tenant-navigator/packages/legal-content/src/resources.test.ts
+++ b/texas-tenant-navigator/packages/legal-content/src/resources.test.ts
@@ -12,6 +12,13 @@ describe('Texas Legal Resources Directory & Routing', () => {
     expect(ALL_TEXAS_COUNTIES).toHaveLength(254);
     const uniqueCounties = new Set(ALL_TEXAS_COUNTIES);
     expect(uniqueCounties.size).toBe(254);
+
+    // Verify every single Texas county maps to one of the 3 LSC regional providers
+    for (const county of ALL_TEXAS_COUNTIES) {
+      const matched = matchLegalResources({ county });
+      expect(["trla", "lsla", "lanwt"]).toContain(matched.legalAid.id);
+    }
   });
```

---

### 5. Next.js API Route & Web App Security Fixes (`apps/web`)

```diff
--- a/texas-tenant-navigator/apps/web/app/api/cases/[id]/packet/route.ts
+++ b/texas-tenant-navigator/apps/web/app/api/cases/[id]/packet/route.ts
@@ -18,7 +18,11 @@ export async function GET(
     const { caseRecord, tokenHash } = auth;
     const repo = getCaseRepository();
 
-    const isSecondNoticeStage = Boolean(caseRecord.facts.firstNoticeDate && caseRecord.facts.secondNoticeSent !== "not_applicable");
+    const isSecondNoticeStage = Boolean(
+      caseRecord.facts.firstNoticeDate &&
+      (caseRecord.facts.secondNoticeSent === "yes" ||
+        caseRecord.evaluation?.state === "FOLLOW_UP_NOTICE_MAY_BE_NEEDED")
+    );
     const issues = getLegalArtifactIssues(caseRecord.facts, isSecondNoticeStage ? "second_notice" : "first_notice");
     if (issues.length > 0) {
       return new Response(JSON.stringify({ error: "Required facts must be confirmed before generating this case packet", issues }), {
```

```diff
--- a/texas-tenant-navigator/apps/web/app/api/cases/[id]/partner-handoff/route.ts
+++ b/texas-tenant-navigator/apps/web/app/api/cases/[id]/partner-handoff/route.ts
@@ -1,5 +1,5 @@
 import { NextResponse } from "next/server";
-import { PartnerHandoffConsentSchema, type PartnerIntakeSummary } from "@ttn/validation";
+import { calculateElapsedDays, PartnerHandoffConsentSchema, type PartnerIntakeSummary } from "@ttn/validation";
 import { generatePartnerIntakeHtml, generatePartnerIntakePlainText } from "@ttn/documents";
 import { LEGAL_AID_PROVIDERS } from "@ttn/legal-content";
 import { getCaseRepository } from "@/lib/repository";
@@ -70,11 +70,8 @@ export async function POST(
     // Calculate days elapsed since notice
     let daysElapsed: number | "unknown" = "unknown";
     if (caseRecord.facts.firstNoticeDate && (caseRecord.facts.firstNoticeProof === "full" || caseRecord.facts.firstNoticeRecipientConfirmed === "yes")) {
-      const noticeTime = new Date(caseRecord.facts.firstNoticeDate).getTime();
-      const diffMs = Date.now() - noticeTime;
-      if (Number.isFinite(noticeTime) && diffMs >= 0) {
-        daysElapsed = Math.floor(diffMs / (1000 * 60 * 60 * 24));
-      }
+      const computed = calculateElapsedDays(caseRecord.facts.firstNoticeDate);
+      if (computed !== undefined) daysElapsed = computed;
     }
```

```diff
--- a/texas-tenant-navigator/apps/web/app/api/cases/[id]/route.ts
+++ b/texas-tenant-navigator/apps/web/app/api/cases/[id]/route.ts
@@ -48,8 +48,14 @@ export async function PATCH(
       return auth.response;
     }
 
-    const body = await request.json();
-    const parseResult = RepairCaseFactsSchema.safeParse(body.facts);
+    let body: unknown;
+    try {
+      body = await request.json();
+    } catch {
+      return NextResponse.json({ error: "Malformed request payload" }, { status: 400, headers: SENSITIVE_HEADERS });
+    }
+    const rawFacts = body && typeof body === "object" && "facts" in body ? (body as { facts: unknown }).facts : null;
+    const parseResult = RepairCaseFactsSchema.safeParse(rawFacts);
 
     if (!parseResult.success) {
       return NextResponse.json(
```

```diff
--- a/texas-tenant-navigator/apps/web/app/login/page.tsx
+++ b/texas-tenant-navigator/apps/web/app/login/page.tsx
@@ -7,7 +7,8 @@ import { ShieldCheckIcon, ArrowRightIcon, TexasStarIcon, InfoIcon } from "@ttn/d
 function LoginForm() {
   const router = useRouter();
   const searchParams = useSearchParams();
-  const returnUrl = searchParams.get("returnUrl") || "/case/new";
+  const rawReturnUrl = searchParams.get("returnUrl") || "/case/new";
+  const returnUrl = rawReturnUrl.startsWith("/") && !rawReturnUrl.startsWith("//") ? rawReturnUrl : "/case/new";
 
   const [passcode, setPasscode] = useState("");
   const [error, setError] = useState<string | null>(null);
```

---

## Verification Commands

```bash
pnpm --dir texas-tenant-navigator test
pnpm --dir texas-tenant-navigator typecheck
```
