### MMFIC // TROWLER
*OSINT Acquisition & Cross-Forum Attribution*
---
#### Overview
* [Wiki Home](wiki)
* [Architecture Overview](1.-architecture-overview)
* [Repository Layout](2.-Repository-Layout)
#### Setup & OPSEC
* [Prerequisites & Install](3.-Prerequisites-&-Installation)
* [Tor Verification](3.-prerequisites--installation#verify-tor-routing-before-crawling)
* [Configuration & `.env`](Home#4-configuration--opsec-guardrails)
* [LLM & Network OPSEC](Home#how-llm-fallback--opsec-work-no-auto-cloud-failover)
#### Usage Guides
* [CLI Mode (`main.py`)](Home#5-using-the-cli-mainpy)
* [Web Dashboard (`dashboard.py`)](Home#6-using-the-web-dashboard-dashboardpy)
* [Dashboard Security & SSH](Home#security-model--authentication)
* [Crawling & HITL CAPTCHA](Home#7-crawling-hitl-captcha--parsing-pipeline)
* [Twitter / X Adapter](Home#twitter--x-adapter-appcrawlertwitter_adapterpy)
* [Multi-Tier Parser Cascade](Home#multi-tier-extraction-cascade-appparserrouterpy)
#### ML Engine (`Model/`)
* [292-Dim Feature Vector](Home#292-dimensional-feature-vector-modelfeaturespy)
* [Self-Supervised Training](Home#self-supervised-temporal-training-modeldata_preppy--modeltrainpy)
* [Three-Way Decision Logic](Home#canonical-three-way-decision-logic-modelthresholdspy)
#### Reference & Support
* [SQLite Schema & Artifacts](Home#9-database--generated-runtime-files)
* [Dashboard REST API](Home#10-dashboard-rest-api-reference)
* [Logging & Diagnostics](Home#11-logging-diagnostics--verification)
* [Troubleshooting & Limits](Home#12-troubleshooting--known-limitations)
* [Contributing (AGPLv3)](Home#13-contributing)
* [Roadmap & Future Work](ROADMAP)
---
<details>
<summary><strong>Quick Commands</strong></summary>
```bash
# CLI
python main.py [--verbose]
# Dashboard (127.0.0.1:5000)
python dashboard.py