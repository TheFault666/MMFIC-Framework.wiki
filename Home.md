# MMFIC (Trowler) Documentation Wiki

**MMFIC (Multi-Modal Forum Identity Correlation)** is an Open Source Intelligence (OSINT) and cross-platform author attribution framework designed to collect posts from adversarial Clearnet platforms and Tor `.onion` forums and mathematically correlate pseudonyms across sites.

It consists of two integrated subsystems:
1. **Trowler (Data Acquisition & Parsing Engine):** A Playwright-based Stealth browser crawler routed over Tor SOCKS5 (`socks5h` DNS isolation) with Human-in-the-Loop (HITL) CAPTCHA handling, multi-tier DOM extraction, and OPSEC-gated LLM schema discovery.
2. **MMFIC Similarity Engine (Attribution & Correlation):** A self-supervised machine learning pipeline that builds 292-dimensional linguistic, behavioral, temporal, and topical author fingerprints stored in SQLite (`Forum_profiles.db`) and scores cross-forum identity pairs using LightGBM with a Three-Way Decision tie-breaker.

> **Legal & Ethical Notice:** Licensed under **GNU AGPLv3**. Operate only against authorized targets and in compliance with applicable laws and research ethics.

---

## Table of Contents

- [1. Architecture Overview](1.-architecture-overview)
- [2. Repository Layout](2.-repository-layout)
- [3. Prerequisites & Installation](3.-prerequisites-&-installation)
- [4. Configuration & OPSEC Guardrails](4.-configuration-&-opsec-guardrails)
- [5. Using the CLI (`main.py`)](5.-Using-the-CLI-(`main.py`))
- [6. Using the Web Dashboard (`dashboard.py`)](6.-Using-the-Web-Dashboard-(`dashboard.py`))
- [7. Crawling, HITL CAPTCHA & Parsing Pipeline](7.-crawling,-hitl-captcha-&-parsing-pipeline)
- [8. Machine Learning & Identity Attribution (`Model/`)](8.-machine-learning-&-identity-attribution-model-(`Model-`))
- [9. Database & Generated Runtime Files](9.-database-&-generated-runtime-files)
- [10. Dashboard REST API Reference](10.-dashboard-rest-api-reference)
- [11. Logging, Diagnostics & Verification](11.-logging,-diagnostics-&-verification)
- [12. Troubleshooting & Known Limitations](12.-troubleshooting-&-known-limitations)
- [13. Contributing](13.-contributing)
- [Roadmap & Future Work](Roadmap-&-Future-Work)

---
