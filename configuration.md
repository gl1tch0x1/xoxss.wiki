# Configuration

XOXSS provides granular control over its scanning engine. While this page covers the most common configuration areas, `xoxss --help` remains the authoritative, generated reference for every available flag.

> 💡 **Tip:** Always check the CLI help output for the most up-to-date flag definitions and default values.

---

## 01 // BUDGETS (HARD LIMITS) ⏱️

Budgets count **actual HTTP exchanges** (redirect hops and retries included), not logical calls. Setting a budget flag to `0` means unlimited.

| FLAG | MEANING |
| :--- | :--- |
| 📡 `--max-requests` | Total wire requests for the scan. |
| 🎯 `--max-requests-per-host` / `--max-requests-per-point` | Per-host / per-point caps. |
| 🛡️ `--reserve-for-confirmation` | Requests held back specifically for browser confirmation. |
| ⏳ `--max-browser-seconds` | Browser lease budget (reserved before launch, settled by measured elapsed time). |
| 🚦 `--max-wall-seconds` | Scan-wide wall-clock deadline with explicit outcome (`completed` / `deadline_exceeded` / `budget_exhausted` / `cancelled`). |
| 📡 `--max-oob-polls` | Out-of-band poll budget. |
| 📦 `--max-response-bytes` | Response body analysis cap (default 5 MiB). |

---

## 02 // SCOPE 🎯

Scope is host/port-based with include/exclude regexes, userinfo rejection, and optional subdomain widening (`--allow-subdomains`, which is enabled by god mode when subdomain enumeration is on). 

*   **Credentials** are strictly pinned to the target origin.
*   **Subdomains:** Can be widened using `--allow-subdomains`.

> ⚠️ **The `scope_exempt` Exception:** Passive recon API fetches (crt.sh, Wayback, etc.) are a deliberate exception. They are infrastructure lookups, not target traffic, but they **remain budget-charged**.

---

## 03 // RATE LIMITING 🚦

*   **`--rate-limit`**: Defaults to `0` (unlimited). *(Note: A finite default was considered but rejected as behavior-breaking).*
*   **`--smart-rate`** (God mode): Enables the adaptive limiter. 
    *   It counts only HTTP 5xx/transport errors as failures (so 404-heavy probing doesn't collapse the rate).
    *   It measures response time excluding limiter wait.

---

## 04 // BROWSER VERIFICATION 🌐

*   **Engine Selection:** `--browser playwright|selenium|chrome|edge|firefox|chromium`
*   **Visibility:** `--headless` / `--show-browser`
*   **Concurrency:** `--browser-workers` (pool capped at 8)
*   **Confirmation Mode:** `--confirm browser|http|auto`

> 🚫 **HTTP-Only Scans:** Using `--no-browser` disables the browser entirely. The highest evidence level achievable in this mode is `high` — it can **never** be `confirmed` without a browser.

---

## 05 // WORDLISTS & PAYLOADS 📚

*   **Built-in Pools:** Curated corpus + bundled LazyXss pack (~7k vectors), catalog, remote lists (opt-in), and custom `--payload-file`.
*   **Path Fuzzing Merge Order:** XOXSS intelligently merges wordlists in the following priority:
    1.  `--endpoint-wordlist` file
    2.  Local SecLists install (`XOXSS_SECLIST_DIR`/`XOXSS_WORDLIST_DIR`, or `~/SecLists`, `/usr/share/seclists`, …)
    3.  Bundled `data/path_wordlist.txt`
    4.  Built-in fallbacks
*   **Tuning Flags:** `--fuzz-words`, `--fuzz-extensions`, `--fuzz-budget`, `--fuzz-hosts`.

> 🛡️ **Sanitizer Guarantee:** All payloads pass the provable sanitizer. No external FQDN fetch targets survive in raw or decoded forms at load time.

---

## 06 // ENVIRONMENT VARIABLES 🔧

Configure runtime behavior and integrations using environment variables:

*   **Core:** `XOXSS_TMPDIR`, `NO_COLOR`
*   **Features:** `XOXSS_AI_KEY` (AI fallback), `XOXSS_INTERACTSH_TOKEN` (self-hosted interactsh)
*   **Directories:** `XOXSS_CACHE_URL` / `XOXSS_SECLIST_DIR`
*   **AI Providers:** OpenAI / Gemini / Anthropic / Ollama keys.

*See `.env.example` and the README → Configuration for full details.*

---

## 07 // PROXY, AUTH & OUTPUT 📡

**Network & Proxy:**
`--proxy`, `--insecure`, `--http2`, `--impersonate`

**Authentication:**
`--headers`, `--cookies`, `--cookie-file`, `--auth-state` (browser session state)

**Output & Reporting:**
`--report` / `--report-dir`, `--state-dir`, `--target-report` / `--no-target-report`, `--target-report-dir`, `--events-jsonl`, `--output`