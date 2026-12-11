# XOXSS Wiki

Welcome to the **XOXSS** wiki — the detailed companion to the [README](https://github.com/gl1tch0x1/xoxss#readme). The README is the fast overview; these pages go deeper on setup, scan modes, verification semantics, outputs, and operations.

---

## 📖 Wiki Pages

| PAGE | WHAT IT COVERS |
| :--- | :--- |
| ⚙️ **[Installation](installation.md)** | Setup paths: automated installer, manual pip, Docker, verification |
| 🚀 **[Quickstart](quickstart.md)** | First scans: god mode, auto mode, HTTP-only triage, CI usage |
| 📊 **[Scan Modes & Profiles](scan-modes-and-profiles.md)** | `quick`/`balanced`/`deep` profiles, `--god`, `--auto`, mass mode, parameter audit |
| 🛡️ **[Detection & Verification](detection-and-verification.md)** | Confidence model, evidence levels, leads vs. unverified vs. confirmed, PoC lifecycle |
| 📄 **[Outputs & Reports](outputs-and-reports.md)** | Per-target directory layout, formats, JSON structure, exit codes, inspector |
| 💾 **[State, Resume & Database](state-resume-and-database.md)** | Checkpoints, candidate lifecycle DB, revalidation, evidence bundles |
| 🔧 **[Configuration](configuration.md)** | Budgets, browser verification, scope, wordlists, environment variables |
| 🚑 **[Troubleshooting & FAQ](troubleshooting-and-faq.md)** | WAFs, 401/403 bypass, browser problems, common questions |

---

## 🎯 What XOXSS Is

XOXSS is an advanced, context-aware, browser-verified XSS scanner for **authorized** security testing. It combines passive/active recon, crawling, context-aware payload probing under a planner-governed budget harness, and browser-confirmed execution evidence.

> ⚠️ **The defining property:** A finding is only called **confirmed** when execution was actually observed (browser dialog/sink oracle or an out-of-band callback). Everything weaker is reported in separate, clearly labelled channels — never silently promoted.

---

## 🛠️ Key Facts & Architecture

| PROPERTY | DETAIL |
| :--- | :--- |
| **🎯 Evidence Discipline** | Confirmed / unverified evidence / leads are strictly separated |
| **🧪 PoC Verification** | URL PoCs are re-executed with a fresh marker before being marked `verified` |
| **💰 Budgets** | Per-wire request ledger, browser leases, wall-clock deadline (`--max-wall-seconds`) |
| **🗓️ Scheduling** | Planner-authoritative ordering with caps, deferral, and resume (`--no-planner` A/B switch) |
| **📦 Storage** | One directory per target holds reports, checkpoint, evidence, screenshots, and the finding DB |
| **🔄 Resume** | Checkpoint + candidate DB survive interruptions; due candidates are revalidated with bounded backoff |

---

### 🚦 Ready to begin?
Start with **[Installation](installation.md)**, then move on to **[Quickstart](quickstart.md)**.