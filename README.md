<div align="center">

# Phishing Detection Browser Extension (Manifest V3)

**Real-time Chrome/Edge Manifest V3 anti-phishing extension combining URL, Domain/DNS, TLS/SSL, and Webpage Content inspection.**

<p>
  <img src="https://img.shields.io/badge/Status-Prototype_%26_Scope_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `phishing-detection-extension`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `phishing-detection-extension-core`.

## Overview

Manifest V3 Chrome/Edge phishing-detection browser extension scoring URL, Domain/DNS, TLS/SSL, and DOM content signals in real time. Public docs & updates.

## Key Capabilities

- **Four-Module Risk Engine**: Inspects URL structure, Domain/DNS signals, TLS/SSL posture, and live webpage content.
- **Manifest V3 Native**: Modern service-worker architecture compatible with Chrome and Edge without heavy cloud dependencies.
- **Actionable Warnings**: Instant popup risk breakdown and clear user warning banners.

## High-Level Architecture

```mermaid
flowchart LR
  Tab["Active Browser Tab (MV3 Content Script)"] --> SW["MV3 Service Worker"]
  SW --> Mod["4-Module Scorer: URL · DNS · TLS · DOM"]
  Mod --> Alert["Risk Badge & Warning Popup"]
```

## Technology Stack

| Component / Technology |
|---|
| `Chrome/Edge Manifest V3` |
| `JavaScript / TypeScript` |
| `URL/DNS/TLS Heuristics` |
| `DOM Content Analysis` |

## Latest Updates

### MV3 Architecture & Scope (2026-08-03)
- Completed 4-module MV3 scaffold, architecture diagrams, and risk-matrix scope specification.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
