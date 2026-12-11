# Detection & Verification

XOXSS operates on a strict evidence discipline. This page outlines the confidence model, lifecycle of findings, and the rules that govern how a candidate becomes a confirmed vulnerability.

---

## 01 // CONFIDENCE MODEL 📊

| CONFIDENCE | MEANING | APPEARS IN NORMAL REPORTS? |
| :--- | :--- | :--- |
| 🟢 **`confirmed`** | Marker executed (browser dialog/sink oracle) or OOB callback answered with the run marker. | **Yes — `findings`** |
| 🟡 **`high`** | Unescaped reflection in an executable document context without browser confirmation (browser unavailable/disabled), or persisted stored evidence. | No — `unverified_evidence` |
| 🟠 **`medium`** | Supporting HTTP evidence without execution proof (stored persistence, dangling-markup capture, unproven CSP gadget / served upload). | No — `unverified_evidence` |
| ⚪ **`low`** | Inert/non-executable reflections, browser-rejected reflections, static pattern hits, secret-pattern hits, external-tool claims. | No — `leads` *(opt-in collection)* |

> 💡 **Diagnostic Opt-in:** Passing `--min-confidence low|medium|high` is the explicit flag that promotes unverified evidence into the main findings list. Collection, dedupe, and `--fail-on` behavior are unaffected by this reporting floor.

---

## 02 // EVIDENCE LEVELS 📈

Findings also carry an `evidence_level` (0–4) and an `evidence_state` that tracks the progression of proof:

`hypothesis` → `reflected` → `context_viable` → `execution_observed` → `confirmed`

> ⚠️ **Strict Requirement:** `confirmed` confidence requires level ≥ 3 — meaning actual execution evidence, never a reflection alone. Browser-rejected candidates (the browser loaded the PoC but nothing executed) are classified as `low` leads; this is rejection evidence, not a medium finding.

---

## 03 // LEADS VS. UNVERIFIED EVIDENCE ⚖️

*   **Leads (`scanner.leads`)**: Low-confidence candidates (inert reflections, static taint/clobber/mXSS pattern hits, extended-analyzer matches, external-tool claims, header/cookie reflections, JS secret pattern hits). These are collected only with `--report-reflections` where the stage requires it; they are always reported separately and **never counted as findings**.
*   **Unverified Evidence**: Medium/high candidates with real supporting evidence but no execution-grade confirmation. These are reported in the JSON `unverified_evidence` array and labelled in console/report sections.

---

## 04 // POC LIFECYCLE 🔄

PoCs are generated **only for confirmed findings**, typed by reproduction method:

| TYPE | WHEN | VALIDATION |
| :--- | :--- | :--- |
| 🔗 **`url`** | GET injection points, DOM/fragment routes | Fresh-marker browser re-execution → `verified` / `failed` / `inconclusive` |
| 📝 **`instructions`** | Stored, blind/OOB | Status `generated`; human reproduction steps, no fabricated URL |
| 📦 **`request_template`** | Authenticated / non-GET | Sanitized template (headers redacted); supply your own session |

> 🛡️ **State Discipline:** A PoC starts as `validation_pending` or `generated` — **never `verified` at creation**. A failed reproduction marks the **PoC** as `failed`; however, the finding itself remains confirmed based on its original evidence. PoC state (`poc_type`, `poc_status`, `validated_at`) is persisted per finding in the candidate DB and surfaced in console blocks and JSON reports.

---

## 05 // CANDIDATE LIFECYCLE 🗺️

Every accepted candidate (findings and leads) is recorded in the finding database with a guarded lifecycle:

```text
detected → pending_validation → validating → confirmed
                    ├→ inconclusive   (timeout / browser unavailable / auth expired — never "rejected")
                    ├→ rejected       (positive non-execution evidence, or superseded)
                    └→ expired        (30-day retention sweep)
```

*   **Revalidation:** Due `pending_validation`/`inconclusive` candidates are revalidated at scan end (`--revalidate-limit`, default 10; max 3 attempts, exponential backoff).
*   **Inspection:** Inspect the full lifecycle at any time with `--list-findings`.

---

## 06 // FALSE-POSITIVE DISCIPLINE 🛡️

XOXSS is built to eliminate noise. 

*   Escaped/inert reflections never become findings.
*   Static candidates require runtime proof to reach `confirmed`.
*   Browser-rejected reflections demote to leads.

> 🏆 **Zero FP Guarantee:** The benchmark corpus (41 cases, including negative controls for escaped, sanitized, comment/textarea/data-attribute, and safe-sink reflections) runs at **FP=0** — see the `benchmarks/` directory in the repository.