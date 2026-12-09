<div align="center">

# Phishing Detection Browser Extension (Manifest V3)

**Real-time Chrome/Edge Manifest V3 anti-phishing extension combining URL, Domain/DNS, TLS/SSL, and Webpage Content inspection.**

<p>
  <img src="https://img.shields.io/badge/Domain-Browser_Security-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Prototype_%26_Scope_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `phishing-detection-extension`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `phishing-detection-extension-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Users encounter zero-hour phishing links and lookalike login pages before blocklists update, while heavy cloud scanning extensions introduce privacy leakage and latency.

### The Solution
**Phishing Detection Browser Extension** is a **Chrome/Edge Manifest V3** extension analyzing active tabs across four orthogonal security modules—**URL**, **Domain/DNS**, **TLS/SSL**, and **Webpage Content**—using fast local heuristics and lightweight checks.

### Key Capabilities
- **Four-Module Risk Engine**: Inspects URL structure, Domain/DNS signals, TLS/SSL posture, and live webpage content.
- **Manifest V3 Native**: Modern service-worker architecture compatible with Chrome and Edge without heavy cloud dependencies.
- **Actionable Warnings**: Instant popup risk breakdown and clear user warning banners.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Extension Standard** | `Manifest V3 (Chrome & Edge)` | Modern service-worker architecture without persistent background pages |
| **Inspection Modules** | `4 independent scorers` | URL · Domain/DNS · TLS/SSL · DOM Webpage Content |
| **Documentation** | `Scope PDF & Risk Matrix` | Detailed attack-trend charts, architecture diagrams, and phase roadmap |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Tab["Active Browser Tab (MV3 Content Script)"] --> SW["MV3 Service Worker"]
  SW --> Mod["4-Module Scorer: URL · DNS · TLS · DOM"]
  Mod --> Alert["Risk Badge & Warning Popup"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Tab as Browser Tab (Content Script)
  participant SW as MV3 Service Worker
  participant Engine as 4-Module Scorer (URL/DNS/TLS/DOM)
  participant UI as Warning Banner & Popup
  Tab->>SW: Page navigation + DOM form signals
  SW->>Engine: Run URL, DNS, TLS & Content heuristics
  Engine-->>UI: Emit composite risk score & warning badge
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> PageLoaded: Tab Navigation
  PageLoaded --> Inspecting: Run 4 MV3 Modules
  Inspecting --> Safe: Score Below Threshold
  Inspecting --> WarningShown: High Risk -> Banner & Popup Alert
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **URL & Lexical Analyzer** | Homograph & Entropy | Detects lookalike punycode domains, suspicious redirects, and IP/obfuscated URLs. |
| **Domain/DNS & TLS Module** | Reputation & Cert Signals | Evaluates domain age/DNS anomalies and TLS certificate posture. |
| **Content & DOM Inspector** | Form & Brand Checks | Flags credential-harvesting forms pointing to mismatched origins. |
| **Popup & Warning UI** | Actionable Risk Breakdown | Explains *why* a page scored high-risk directly in the browser. |

### Technology Stack
`Chrome/Edge Manifest V3` `JavaScript / TypeScript` `URL/DNS/TLS Heuristics` `DOM Content Analysis`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **MV3 Skeleton & Scope Specification PDF** | `Completed` | Built 4-module scaffold, architecture diagrams, and risk matrix. |
| **Heuristic Tuning & Optional On-Device ML** | `Planned` | Expanding test corpus and optional TensorFlow.js scoring. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Opened public overview and release notes; detection rules and source remain in `phishing-detection-extension-core`.

### MV3 Architecture & Scope (2026-08-03)
- Completed 4-module MV3 scaffold, architecture diagrams, and risk-matrix scope specification.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Does it work on both Chrome and Edge?</strong></summary>

Yes — it targets standard Chromium Manifest V3 APIs.

</details>

<details>
<summary><strong>Where is the private source code?</strong></summary>

Maintained privately in `phishing-detection-extension-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

