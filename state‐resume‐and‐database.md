# State, Resume & Finding Database

XOXSS keeps three complementary stores per target. They serve different purposes and are often confused — here is the exact split:

| STORE | LOCATION | PURPOSE |
| :--- | :--- | :--- |
| 💾 **Checkpoint (JSON)** | `<target-dir>/state/<host>-<digest>.json` | Resume: scanned URLs, findings/leads, scheduler state, baselines, markers, audit head. |
| 🗄️ **Finding Database (SQLite)** | `<target-dir>/temp/findings.db` | Candidate **lifecycle**: validation states, PoC records, append-only history. |
| 📦 **Evidence Bundles** | `<target-dir>/evidence/<finding-id>/` | Per-finding redacted request/response/state + SHA-256 manifest. |

---

## 01 // CHECKPOINT & RESUME 💾

The checkpoint is written atomically (`os.replace`) after each finding (forced), periodically during the scan (debounced), and always at scan end/cancel. 

Re-running the same target resumes at the first unscanned URL and dedupes findings across runs.

*   🚫 `--no-state` — Disables checkpoint persistence (finding DB becomes in-memory).
*   🔄 `--no-resume` — Ignores and resets the existing checkpoint for a clean pass.

> 💡 **Pro-Tip:** After significantly changing payloads, scope, auth, or crawl settings, re-run with `--no-resume` so already-scanned URLs are not skipped.

---

## 02 // FINDING DATABASE 🗄️

XOXSS uses SQLite (stdlib `sqlite3`, WAL mode) located at `<state-dir>/target_report/<target>/temp/findings.db`. 

Every accepted candidate — confirmed findings **and** low leads — is recorded with a guarded lifecycle:

```text
detected → pending_validation → validating → confirmed
                    ├→ inconclusive  (transient failure; next attempt scheduled)
                    ├→ rejected      (positive non-execution evidence / superseded)
                    └→ expired       (30-day retention sweep at open)
```

### 🚨 Rules That Matter:
*   **Timeouts are never `rejected`** — they become `inconclusive` with backoff.
*   Stronger evidence upgrades a row in place; weaker duplicates never downgrade.
*   A lead upgraded to a confirmed finding supersedes the old candidate row.
*   Every transition and PoC outcome is appended to `validation_history` — results are **never overwritten silently**.
*   **No credentials are stored** (payloads are the sanitized test payloads already in reports; request headers are not persisted in the DB).

> ⚙️ **Schema Versioning:** XOXSS uses `PRAGMA user_version`. Opening a newer DB with an older schema version runs migrations automatically.

---

## 03 // REVALIDATION 🔄

At scan end (while the pool is still alive), due `pending_validation`/`inconclusive` candidates are retried. This is bounded by:
*   `--revalidate-limit` (default 10)
*   Max 3 attempts
*   Exponential backoff (persisted in `next_attempt_at`)

**Outcomes:**
*   ✅ **Confirmed:** Fresh-marker PoC execution succeeds.
*   ❌ **Rejected:** Browser executes the PoC and nothing fires.
*   ⏳ **Inconclusive:** Timeout / no browser / auth expired (will retry later).
*   📝 **Manual Required:** Non-URL-reproducible candidates (stored/blind) stay `inconclusive` with a "manual validation required" note rather than being guessed at.

Inspect everything with: `xoxss --list-findings [--finding-id <prefix>]`

---

## 04 // EVIDENCE BUNDLES 📦

For each finding, XOXSS generates a bundle under `evidence/<finding-id>/`:

*   📄 `finding.json`
*   📥 `request.json` *(redacted)*
*   📤 `response.json`
*   📊 `state.json`
*   🔍 `scan.json`
*   🔐 `manifest.json` *(SHA-256 per artifact)*

> 🛡️ **Integrity:** Bundles are written atomically at acceptance time. Bundle verification is available via `EvidenceStore.verify_bundle`.