# Outputs & Reports

XOXSS generates comprehensive, isolated artifacts for every scan, ensuring that evidence and state are always preserved for audit and review.

---

## 01 // PER-TARGET DIRECTORY LAYOUT 📂

Every scan stores **all** artifacts in one directory per target, created at scan start:

```text
<state-dir>/target_report/<target-slug>/        (default .xoxss/target_report/)
├── xoxss-<host>-<tag>-<YYYYmmdd-HHMMSS>.<ext>   # timestamped reports
├── xoxss-<host>-<tag>-latest.<ext>              # copies of the newest run
├── state/<host>-<digest>.json                   # checkpoint / resume
├── temp/findings.db                             # candidate lifecycle + PoC records
├── evidence/<finding-id>/                       # per-finding bundles
└── screenshots/<token>.png                      # browser proof images
```

> 💡 **Target Slugs:** The slug is `<host>[-<path>]-<digest6>` of the normalized target. This ensures same-host targets on different ports/paths never collide.
> 
> **Overrides:** Override the root with `--target-report-dir PATH`. Restore the legacy flat layout (`<state-dir>/…` + `<report-dir>/…`) with `--no-target-report`.

---

## 02 // REPORT FORMATS (`--report`, default `all`) 📄

| FORMAT | EXTENSION | CONTENTS |
| :--- | :--- | :--- |
| 🧱 **JSON** | `.json` | Full payload: stats, recon, planner block, audit head, confirmed `findings`, `unverified_evidence`, `leads`, per-finding PoC state. |
| 📝 **Markdown** | `.md` | Human-readable summary + per-finding evidence and PoC blocks. |
| 🌐 **HTML** | `.html` | Self-contained dark-theme report with screenshot lightbox. |
| 🛡️ **SARIF** | `.sarif` | SARIF v2.1.0 for code-scanning platforms (confirmed findings by default). |
| 📋 **Compliance** | `.compliance.json` | OWASP/PCI/HIPAA control mapping per finding. |
| 🤝 **Collaboration** | `.collab.json` | Deduplicated triage bundle for team workflows. |

*   `--report none` disables file reports (console only).
*   `--report-dir` controls the legacy flat layout root.

---

## 03 // STRICT REPORTING RULE 🚨

> ⚠️ **Confirmed Findings Only:** Normal reports contain **confirmed findings only**. Medium/high evidence is placed in `unverified_evidence`; low candidates are in `leads`. 
> 
> Use `--min-confidence low|medium|high` as the explicit diagnostic opt-in to include unverified evidence in the main list. 
> 
> `findings_total` counts the reported (confirmed) findings; `stats.findings` counts everything collected.

---

## 04 // EXIT CODES 🚦

| CODE | MEANING |
| :--- | :--- |
| ✅ `0` | Completed; no finding met the `--fail-on` floor. |
| ❌ `1` | Fatal error, missing dependency, invalid configuration, or `--doctor` failure. |
| 🚨 `2` | A finding met the `--fail-on`/`--fail-on-findings` floor, or invalid CLI usage. |
| 🛑 `130` | Interrupted (Ctrl+C); checkpoint saved. |

---

## 05 // REPLAY 🔄

Re-verify a single reported finding (performs one request + one browser check):

```bash
# Replay by finding ID prefix
xoxss --replay <finding-id-prefix>

# Replay using a specific report file
xoxss --replay <id> --replay-report <path-to-report.json>

# Replay with authenticated session
xoxss --replay <id> --cookies "session=YOUR_SESSION"
```

> 🔐 **Security Note:** Redacted credentials are never replayed literally — you must supply your own active session.

---

## 06 // FINDINGS INSPECTOR 🔍

Use the inspector to view the full candidate lifecycle directly from the CLI:

```bash
# View lifecycle counts + candidate list
xoxss --list-findings

# View a single candidate's PoC state + history
xoxss --list-findings --finding-id <prefix>
```

---

## 07 // OPT-IN STREAMS 📡

Additional logging and event streams can be enabled via flags:

*   **`--events-jsonl PATH`** — Hash-chained JSONL lifecycle/finding events (audit head also finalized into checkpoint + JSON `audit` block).
*   **`--output`** / **`--log-file PATH`** — Full text log.