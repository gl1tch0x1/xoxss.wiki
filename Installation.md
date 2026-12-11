# Installation

XOXSS runs on **Python 3.9+** and works with or without a browser. Pick the setup path that best matches your environment.

---

## 01 // AUTOMATED SETUP (RECOMMENDED) 🚀

For a fresh clone, the installer creates `.venv`, installs the core package, Playwright with Chromium, and any optional extras you select:

```bash
git clone https://github.com/gl1tch0x1/xoxss.git
cd xoxss

# Interactive setup
./install.sh            

# Non-interactive setup (installs all extras)
./install.sh --yes      
```

**Verify the installation without scanning anything:**

```bash
python -m xoxss --doctor
```

> 🩺 **What `--doctor` does:** It reports interpreter/package versions, browser availability, optional-dependency status, and provider configuration to ensure your environment is ready.

---

## 02 // MANUAL INSTALLATION ⚙️

If you prefer to manage your own virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Core + dev tools (pytest, ruff, pyright, coverage)
pip install -e ".[dev]"          

# Optional: Playwright browser backend
pip install -e ".[playwright]"   
python -m playwright install chromium
```

### 📦 Optional Extras

| EXTRA | ENABLES |
| :--- | :--- |
| 📡 `.[interactsh]` | Native interactsh OOB decryption (`cryptography`) |
| ⚡ `.[http2]` | HTTP/2 transport + TLS impersonation (`curl_cffi`) |
| 🌳 `.[ast]` | Tree-sitter CST taint backend (regex analyzer remains the fallback) |
| 🗄️ `.[redis]` | Shared response cache (`--cache-url`) |
| 🌐 `.[browser]` | Selenium stack (alternative to Playwright) |

---

## 03 // DOCKER 🐳

Run XOXSS in an isolated container:

```bash
docker build -t xoxss .
docker run --rm -v "$PWD/.xoxss:/app/.xoxss" xoxss https://target.example
```

---

## 04 // SYSTEM REQUIREMENTS 📋

| COMPONENT | REQUIRED | NOTES |
| :--- | :--- | :--- |
| 🐍 **Python 3.9+** | **Yes** | CI covers 3.9–3.14 |
| 📦 **`aiohttp`, `beautifulsoup4`** | **Yes** | HTTP engine, crawling/parsing |
| 🌐 **Playwright / Selenium** | *For browser mode* | `--no-browser` for HTTP-only scans |
| 🔐 **`cryptography`** | *Optional* | Native `--interactsh` decryption |
| ⚡ **`curl_cffi`** | *Optional* | `--http2` transport |
| 🌳 **`tree-sitter`** | *Optional* | CST taint backend |
| 🧰 **External tools**<br/>*(dalfox, nuclei, subfinder, gau, katana, ffuf, …)* | *Optional* | Used opportunistically when on `PATH`. Absence never breaks a scan. |

---

**Next Step:** Ready to run your first scan? Proceed to **[Quickstart →](quickstart.md)**