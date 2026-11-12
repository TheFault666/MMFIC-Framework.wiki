**MMFIC (Multi-Modal Forum Identity Correlation)** is an Open Source Intelligence (OSINT) and cross-platform author attribution framework designed to collect posts from adversarial Clearnet platforms and Tor `.onion` forums and mathematically correlate pseudonyms across sites.

It consists of two integrated subsystems:
1. **Trowler (Data Acquisition & Parsing Engine):** A Playwright-based Stealth browser crawler routed over Tor SOCKS5 (`socks5h` DNS isolation) with Human-in-the-Loop (HITL) CAPTCHA handling, multi-tier DOM extraction, and OPSEC-gated LLM schema discovery.
2. **MMFIC Similarity Engine (Attribution & Correlation):** A self-supervised machine learning pipeline that builds 292-dimensional linguistic, behavioral, temporal, and topical author fingerprints stored in SQLite (`Forum_profiles.db`) and scores cross-forum identity pairs using LightGBM with a Three-Way Decision tie-breaker.

> **Legal & Ethical Notice:** Licensed under **GNU AGPLv3**. Operate only against authorized targets and in compliance with applicable laws and research ethics.
