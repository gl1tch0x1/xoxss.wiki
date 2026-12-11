# Quickstart

Get up and running with XOXSS. Choose the execution mode that fits your current objective.

---

## 01 // GOD MODE (EVERYTHING ON) 👑

```bash
xoxss https://target.example --god
```

> ⚡ **Note:** Enables every scanner, analyser, browser verifier, and OOB channel at maximum budgets. Explicit flags and `--no-*` opt-outs still win. *(e.g., `--god --no-browser` stays HTTP-only).*

---

## 02 // AUTO MODE (DOMAIN-FIRST, AUTONOMOUS) 🤖

```bash
xoxss target.example --auto
```

> ⚠️ **Note:** Cannot be combined with `--mass` or `--param-audit`. 
> 
> This mode automates the full lifecycle: **Recon → crawl → surface mapping → probes → browser verification → chaining → reports**, all with safe, predefined budgets.

---

## 03 // FAST HTTP-ONLY TRIAGE ⚡

```bash
xoxss https://target.example/search?q=test --no-browser --confirm http
```

> 🏃 **Note:** No browser launch. Reflection evidence is reported as `high` (HTTP evidence) instead of `confirmed`, allowing for rapid initial triage.

---

## 04 // CI USAGE 🏗️

Integrate XOXSS seamlessly into your CI/CD pipelines:

```bash
xoxss https://target.example --profile quick --report sarif --fail-on confirmed
echo $?   # 2 when a confirmed finding exists
```

**Understanding Exit Codes:**

| CODE | MEANING |
| :--- | :--- |
| `0` | Clean (no findings met the threshold) |
| `1` | Fatal or configuration error |
| `2` | `--fail-on` floor was met (e.g., a confirmed finding exists) |
| `130` | Interrupted (checkpoint saved) |

*SARIF reports are saved to the per-target report directory (see [Outputs & reports](outputs-and-reports.md)).*

---

## 05 // WHERE RESULTS LAND 📂

Every artifact for the scan is stored in a single, isolated per-target directory:

```text
.xoxss/target_report/<target-slug>/
├── xoxss-<host>-<tag>-<stamp>.json/.md/.html/.sarif  (+ *-latest.* copies)
├── state/            # checkpoint / resume data
├── temp/findings.db  # candidate lifecycle + PoC records
├── evidence/         # per-finding bundles (redacted, SHA-256 manifest)
└── screenshots/
```

---

## 06 // INSPECTING CANDIDATES 🔍

By default, normal output contains **confirmed** findings only. To see the full candidate lifecycle (pending/inconclusive/rejected, PoC status, validation history), use the following commands:

```bash
xoxss --list-findings
xoxss --list-findings --finding-id <prefix>
```

> 📖 **Learn More:** See the [Detection & verification](detection-and-verification.md) page for the confidence model behind this behavior.