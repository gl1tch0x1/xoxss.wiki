# Troubleshooting & FAQ

Encountering unexpected results or errors? This page covers the most common issues operators face and how to resolve them quickly.

---

## 01 // WHY DID A SCAN REPORT 0 FINDINGS? 🤔

Before concluding the target is clean, check the labelled channels in your output:

*   **`unverified_evidence`** (JSON) / console section — Medium/high evidence without execution proof. *(Re-run with a browser if the scan was HTTP-only).*
*   **`leads`** — Low candidates; collect them with `--report-reflections`.
*   **Detector failures** in the summary/JSON (`detector_failures`) — A failed detector means **incomplete coverage**, not a clean target.

> 🩺 **Diagnostic Tip:** Run `xoxss --doctor` to check for missing optional imports or dependencies.

---

## 02 // PATH FUZZING FOUND 0 PATHS 🛣️

The fuzzer explains itself in the output. Common causes include:

*   **Bot walls / challenge pages** (DataDome, Cloudflare Turnstile): Every probe returns the same challenge page as the calibration request, so paths are indistinguishable. *(Reported explicitly, not as a clean zero).*
*   **WAF-blocked probes** (baseline calibration returns 401/403/429): Reported as "indistinguishable", not "nothing exists".
*   **All probes error/timeout**: Reported with specific counts.

> 💡 **Mitigation:** Try `--tamper` chains, `--user-agent` variants, or authenticated requests for WAF-fronted targets.

---

## 03 // 401/403 ROUTES: BYPASS PROBING 🔓

With `--bypass-403`, the engine attempts:
*   Header spoofing (IP/URL/host/method)
*   Path mutations (`/..;/`, encoded dots, semicolons, …)
*   Safe method probes against 401/403 baselines

These are ordered by shapes already learned per host, bounded by `--bypass-attempts`, and early-exit on first acceptance. 

Verified bypasses are replayed automatically while testing those routes and reported as `Access control bypass (401/403)` findings. 

> 🔄 **Manual Reproduction:** Use the finding's curl PoC (technique headers/method included) or `--replay`.

---

## 04 // BROWSER PROBLEMS 🌐

*   **"No browser available"** — Install Playwright (`pip install -e ".[playwright]"` + `playwright install chromium`) or use a local Chrome/Edge/Firefox. God mode auto-selects.
    > ⚠️ HTTP-only evidence caps at `high` without a browser.
*   **Browser checks time out** — Raise `--timeout` or lower `--browser-workers`; check `--max-browser-seconds` leases in the JSON `verification` block.
*   **Selenium driver errors** — Run `--doctor` to see driver resolution; see README → Troubleshooting.

---

## 05 // RESULTS LOOK STALE / DUPLICATED 🔄

Resume is **on by default**: re-running the same target loads the checkpoint and dedupes findings. 

For a clean pass, use:
*   `--no-resume` (resets checkpoint)
*   `--no-state` (no persistence at all)

> 📁 **Comparison:** Per-target directories make it easy to compare runs. Each run adds timestamped reports beside `-latest` copies.

---

## 06 // PASSIVE SOURCES FAILING (CRT.SH, WAYBACK, OTX…) 📡

Source failures are surfaced by name in the recon sections (HTTP status or timeout). Common causes:
*   OTX/urlscan need API keys (403).
*   archive.org rate limits/timeouts.
*   No outbound internet from the scan host.

> 🛡️ **Graceful Degradation:** Other sources still contribute. A total source failure warns explicitly instead of silently returning zero.

---

## 07 // PERFORMANCE TUNING ⚡

*   **Quick Triage:** Lower `--max-urls` / `--fuzz-budget`.
*   **Large Crawls:** Raise `--concurrency` (bounded by `--per-host-concurrency`).
*   **Shared Cache:** Use `--cache-url redis://…` to share cached GET responses across scans.
*   **CI Pipelines:** Use `--profile quick` (HTTP-only, local payloads, SARIF out).

---

## 08 // REPORTING A FALSE POSITIVE 🐛

Found a bug? Help us improve XOXSS! 

Open a False Positive issue (template in `.github/ISSUE_TEMPLATE/`) with:
1.  The finding JSON (redacted).
2.  The target context.
3.  Why the evidence does not hold up.

> 🧪 **Regression Testing:** FP reductions are regression-tested against the benchmark corpus before merging.