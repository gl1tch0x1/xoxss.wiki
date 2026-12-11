# Scan Modes & Profiles

XOXSS provides multiple operational modes and profiling presets to balance speed, depth, and stealth depending on your assessment goals.

---

## 01 // SCAN PROFILES (`--profile`) ⚙️

Explicit command-line flags always override profile presets.

| PROFILE | BEHAVIOR |
| :--- | :--- |
| 🏃 **`quick`** | HTTP-only, local payloads, no crawl by default. Ideal for fast triage and CI pipelines. |
| ⚖️ **`balanced`** *(default)* | Normal defaults: discovery, browser confirmation when available, local + bundled corpora. |
| 🔍 **`deep`** | Deep crawl preset (See [Deep Preset](#02--deep-preset---deep-) below). |

---

## 02 // DEEP PRESET (`--deep`) 🌊

When maximum surface coverage is required, the deep preset configures:
*   **Crawl Depth:** 5
*   **Max URLs:** 1,500
*   **Discovery:** Robots/sitemap/JS + path discovery
*   **Testing:** Parameter fuzzing

---

## 03 // GOD MODE (`--god` / `--yolo`) 👑

The supreme preset: every capability is turned on and budgets are pushed to the ceiling. This includes:
*   **Crawl:** Depth 8, 5,000 URLs, 100 JS files
*   **Payloads:** 24 payloads/point
*   **Concurrency:** 32 workers × 48 concurrent requests
*   **Fuzzing:** Budget of 1,500
*   **Features:** All analyzers, browser verification, OOB (interactsh auto-registered when `cryptography` is installed), and external tools when present on `PATH`.

```bash
# Enable everything
xoxss https://target.example --god

# Opt-outs still win (this will remain HTTP-only)
xoxss https://target.example --god --no-browser
```

---

## 04 // AUTO MODE (`--auto`) 🤖

An autonomous, domain-first pipeline. Pass a bare domain and little else. 

> ⚠️ **Mutually Exclusive:** Cannot be combined with `--mass` or `--param-audit`.

**The Pipeline:**
Recon → Crawl → Surface Mapping → Creative Probes → Mutation/Evasion → Browser Verification → Chain Analysis (Executed with safe budgets).

---

## 05 // MASS MODE (`--mass`) 📡

A lightweight sweep engine designed for large URL lists. 

> 🚫 **Browser:** Disabled by default to maximize speed.

**Key Characteristics:**
*   **Scope Validation:** Enforced up front (`--include`/`--exclude` apply to listed URLs too).
*   **Output:** Findings stream directly to JSONL.
*   **Budgets:** Controlled via flags like `--max-requests-per-host`.

---

## 06 // PARAMETER AUDIT (`--param-audit`) 🕵️

A collector-style parameter discovery mode with batched reflection probing. 

*   Utilizes the shared batching path for **GET query params, form bodies, and JSON bodies**.
*   Can optionally be fed by Wayback/passive URL sources.

---

## 07 // PLANNER ON/OFF (A/B) 🗓️

The candidate scheduler is **planner-authoritative** by default. It handles the ordering, deduplication, capping, rotation, and deferral of injection-point investigations within your budget.

`--no-planner` restores the legacy investigate-everything path for honest A/B comparison on identical fixtures and budgets.

> 🧠 **Important Distinction:** The planner controls **scheduling only** — it never supplies vulnerability confidence.