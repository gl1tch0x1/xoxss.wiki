# XOXSS | ADVANCED XSS RESEARCH FRAMEWORK

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:080808,35:280000,70:8B0000,100:FF2020&height=230&section=header&text=XOXSS&fontSize=90&fontColor=ffffff&fontAlignY=42&desc=ADVANCED%20CROSS-SITE%20SCRIPTING%20RESEARCH%20FRAMEWORK&descSize=14&descAlignY=64&animation=fadeIn" width="100%" />
  
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3000&pause=900&color=FF3030&center=true&vCenter=true&width=750&lines=RECONNAISSANCE+%2F+CONTEXT+ANALYSIS+%2F+EXECUTION;DISCOVER.+PROBE.+VERIFY.+DOCUMENT.;BROWSER-VERIFIED+XSS+DETECTION;EVIDENCE+OVER+ASSUMPTIONS" alt="XOXSS animated tagline" />

  <br/>

  <a href="https://github.com/gl1tch0x1/xoxss"><img src="https://img.shields.io/badge/PROJECT-XOXSS-cc0000?style=for-the-badge&logo=github&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/DOMAIN-WEB%20SECURITY-181818?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FOCUS-XSS%20RESEARCH-181818?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MODE-AUTHORIZED%20TESTING-181818?style=for-the-badge" />

  <hr>
  
  <b>THE ATTACK SURFACE IS ONLY THE BEGINNING.</b><br/>
  Map the input. Understand the context. Prove the execution.
</div>

## 00 // MISSION BRIEF

XOXSS is an advanced, context-aware, browser-verified Cross-Site Scripting scanner engineered for authorized security assessments.

It combines reconnaissance, intelligent crawling, context-aware payload probing, planner-governed execution budgets, and real browser verification into one coordinated assessment workflow.

Unlike scanners that treat reflected payloads as successful findings, XOXSS demands execution evidence.

**A reflection is a lead. An execution is proof.**

---

## 01 // DOCUMENTATION TERMINAL

> **System Modules:** Access the knowledge base for XOXSS deployment and operation.

| ID | MODULE | DESCRIPTION |
| :--- | :--- | :--- |
| `01` | **[Installation](https://github.com/gl1tch0x1/xoxss/wiki/Installation)** | Environment setup and dependencies |
| `02` | **[Quickstart](https://github.com/gl1tch0x1/xoxss/wiki/Quickstart)** | Launch your first assessment |
| `03` | **[Scan Modes & Profiles](https://github.com/gl1tch0x1/xoxss/wiki/Scan-Modes-and-Profiles)** | Reconnaissance and scanning strategies |
| `04` | **[Detection & Verification](https://github.com/gl1tch0x1/xoxss/wiki/Detection-and-Verification)** | Context analysis and execution evidence |
| `05` | **[Outputs & Reports](https://github.com/gl1tch0x1/xoxss/wiki/Outputs-and-Reports)** | Findings, screenshots and reporting |
| `06` | **[State & Resume](https://github.com/gl1tch0x1/xoxss/wiki/State-Resume-and-Database)** | Checkpoints and finding database |
| `07` | **[Configuration](https://github.com/gl1tch0x1/xoxss/wiki/Configuration)** | Operational parameters and settings |
| `08` | **[Troubleshooting & FAQ](https://github.com/gl1tch0x1/xoxss/wiki/Troubleshooting-and-FAQ)** | Diagnostics and common issues |

---

## 02 // OPERATIONAL ARCHITECTURE

**The XOXSS Assessment Lifecycle**

```mermaid
flowchart LR
    A(["🎯 TARGET SCOPE\nAuthorized Target"]) --> B["📡 RECONNAISSANCE\nPassive / Active Recon"]
    B --> C["🕷️ CRAWLING\nEndpoints / Inputs"]
    C --> D["🔍 CONTEXTUAL ANALYSIS\nReflection / Injection"]
    D --> E["⚡ CONTROLLED PROBING\nPlanner / Payload Engine"]
    E --> F["🌐 BROWSER VERIFICATION\nBrowser / OOB Evidence"]
    F --> G["⚖️ FINDING ENGINE\nConfirm / Unverified"]
    G --> H(["📄 REPORT &amp; EVIDENCE\nScreenshots / PoCs"])
```

---

## 03 // CORE CAPABILITIES

<table>
  <tr>
    <td width="50%" valign="top">
      <b>🎯 RECONNAISSANCE ENGINE</b><br/>
      <i>Discover the attack surface before testing it.</i>
      <ul>
        <li>Passive and active reconnaissance</li>
        <li>Endpoint and parameter discovery</li>
        <li>Intelligent crawling</li>
        <li>Candidate identification</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>🔍 CONTEXT-AWARE DETECTION</b><br/>
      <i>Understand where and how input is processed.</i>
      <ul>
        <li>Reflection analysis</li>
        <li>Injection-context identification</li>
        <li>Context-aware payload probing</li>
        <li>Candidate prioritization</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🌐 BROWSER-VERIFIED EXECUTION</b><br/>
      <i>Move beyond theoretical detection.</i>
      <ul>
        <li>Real browser execution checks</li>
        <li>Fresh-marker PoC revalidation</li>
        <li>Out-of-band callback evidence</li>
        <li>Execution-backed finding classification</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>⚙️ OPERATIONAL CONTROL</b><br/>
      <i>Maintain control throughout the assessment.</i>
      <ul>
        <li>Planner-governed request budgets</li>
        <li>Per-wire request ledger</li>
        <li>Browser resource leases</li>
        <li>Wall-clock execution deadlines</li>
        <li>Checkpoint and resume support</li>
      </ul>
    </td>
  </tr>
</table>

---

## 04 // EVIDENCE CLASSIFICATION

**Not every interesting response is a vulnerability.**

| STATUS | CLASSIFICATION | REQUIREMENT |
| :--- | :--- | :--- |
| 🔴 **CONFIRMED** | Confirmed execution | Browser or valid OOB execution evidence |
| 🟡 **UNVERIFIED** | Unverified finding | Potential vulnerability awaiting proof |
| ⚪ **LEAD** | Reconnaissance lead | Interesting input or behavior |
| 🟢 **VERIFIED PoC** | Verified reproduction | Fresh-marker URL PoC re-execution |

> ⚠️ **XOXSS PRINCIPLE:** Never promote a reflection to confirmed XSS without actual execution evidence.

---

## 05 // ENGINEERING & RELIABILITY

| COMPONENT | FUNCTION |
| :--- | :--- |
| **Request Ledger** | Tracks actual network request consumption |
| **Budget Harness** | Enforces scan limits |
| **Browser Leases** | Controls browser resource allocation |
| **Deadline Controller** | Enforces wall-clock limits |
| **Checkpoint Engine** | Preserves assessment progress |
| **Candidate Database** | Stores discovered candidates |
| **Revalidation Scheduler** | Rechecks due candidates with bounded backoff |
| **Evidence Store** | Preserves screenshots and execution artifacts |

> 📁 *Each target receives an isolated working directory containing its reports, checkpoints, evidence, screenshots, and finding database.*

---

## 06 // BEGIN YOUR ASSESSMENT

```bash
# Step 01 — Clone the repository
git clone https://github.com/gl1tch0x1/xoxss.git

# Step 02 — Enter the project directory
cd xoxss

# Step 03 — Follow the installation guide
```

**Proceed to the next phase:**

| [🚀 INSTALLATION →](https://github.com/gl1tch0x1/xoxss/wiki/Installation) | [⚡ QUICKSTART →](https://github.com/gl1tch0x1/xoxss/wiki/Quickstart) | [🔧 CONFIGURATION →](https://github.com/gl1tch0x1/xoxss/wiki/Configuration) |
| :--- | :--- | :--- |

---

## 07 // PROJECT PHILOSOPHY

```text
[ RECON ]       Understand the surface.
[ ANALYZE ]     Identify the execution context.
[ PROBE ]       Test with controlled payloads.
[ VERIFY ]      Demand browser execution evidence.
[ DOCUMENT ]    Preserve reproducible findings.
```

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:080808,50:500000,100:cc0000&height=3&section=footer" width="100%" />
  
  <br/>
  
  <h3>XOXSS // OFFENSIVE SECURITY RESEARCH</h3>
  
  <sub>ENGINEERED FOR PRECISION. BUILT AROUND EVIDENCE.</sub>
  
  <br/><br/>
  
  <a href="https://github.com/gl1tch0x1/xoxss"><b>SOURCE CODE</b></a> &nbsp;·&nbsp; 
  <a href="Installation"><b>DOCUMENTATION</b></a> &nbsp;·&nbsp; 
  <a href="Troubleshooting-and-FAQ"><b>SUPPORT</b></a>
  
  <br/><br/>
  
  <sub>⚠️ AUTHORIZED SECURITY TESTING ONLY. ⚠️</sub>
</div>