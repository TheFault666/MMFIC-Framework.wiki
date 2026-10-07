# MMFIC User Manual

This manual provides an in-depth guide to operating the MMFIC framework via the Command Line Interface (CLI) and the Web Dashboard.

## 1. The Web Dashboard (`dashboard.py`)
The dashboard is the recommended way to run long, multi-hour crawls because it provides real-time logs and gracefully handles anti-bot interruptions.
* **Launch:** Run `python dashboard.py` and open `http://127.0.0.1:5000` in your browser.
* **Human-In-The-Loop (HITL):** If Trowler hits a Cloudflare Turnstile or Twitter Login Wall that it cannot autonomously bypass, the Dashboard UI will flash a warning. A visible Chromium window will pop up on your machine. Once you manually solve the CAPTCHA or log in, click **"I Solved It/Resume Crawl"** in the Dashboard, and the background crawler will seamlessly resume with the new authenticated session.

---

## 2. The CLI Engine (`main.py`)
The CLI is designed for fast, targeted data acquisition and running the Machine Learning correlation models. Run `python main.py` to access the interactive menu.

### Mode 1: General Forum Crawl
Use this to ingest an entire darkweb forum board.
* **Target:** Provide the base URL of the forum index (e.g., `http://dready...onion/d/OSINT`).
* **Depth:** You will be prompted for how many index pages to scrape, and how many individual threads per page to explore. 
* **Data Flow:** Trowler will automatically pass the raw HTML to the LLM (Gemini/Claude) to infer the schema, extract the posts, and save them to `crawl_data.json`.

### Mode 2: Targeted User Crawl
Use this to build a profile on a specific threat actor.
* **Target:** Provide a direct link to a user's profile (e.g., `https://x.com/<username>` or a forum profile).
* **Behavior:** Trowler will exclusively scrape posts authored by that specific user, filtering out all noise, and save the dataset to `user_data_[username].json`.

### Mode 3: Identity Comparison Engine (ML)
This mode activates the MMFIC Core to mathematically correlate anonymous identities.
1. **Train Model:** If you haven't already, the engine will prompt you to train the NLP model on your `crawl_data.json` dataset to learn baseline linguistic features (TF-IDF, Topic Modeling, stylometry).
2. **1-to-1 Comparison:** Select two users from your database. The engine will compare their grammar, sentence length, vocabulary richness, and topic distribution, returning a percentage likelihood that they are the same person.
3. **1-to-Many (One-vs-All):** Input a single target user. The ML engine will scan the entire database and rank all other pseudonyms, flagging any accounts that exhibit identical linguistic fingerprints.