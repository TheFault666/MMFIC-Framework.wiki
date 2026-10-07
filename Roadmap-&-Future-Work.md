# Roadmap & Future Work

While MMFIC correlates cross-forum pseudonyms using conversational data, there are several architectural limits we are actively working to overcome. Below is our roadmap for future development. Community contributions and Pull Requests targeting these areas are highly encouraged!

## 1. Interaction Graph Smoothing (Sparsity Handling)
**Current State:** The split-halving training method requires an account to have at least two posts to extract enough variance for classification. Accounts with fewer posts suffer from data sparsity.
**Future Work:** Implement **Interaction Graph Smoothing**. By building a graph of reply-and-quote relationships, we can infer and smooth stylometric features for low-post users by taking a convex combination of their representations with their first-order dialogue partners (relying on the assumption of network homophily).

## 2. O(n²) Scaling & Locality-Sensitive Hashing
**Current State:** Comparing every user against every other user scales quadratically $O(n^2)$. At 10,000 accounts, this requires roughly 50 million pairwise comparisons, bottlenecking the LightGBM classifier.
**Future Work:** 
* Implement **Locality-Sensitive Hashing (LSH)** to pre-filter candidate pairs.
* Batch difference vectors into a single matrix for vectorized LightGBM prediction.
* Migrate from SQLite to a sharded/distributed database backend for deployments beyond a few thousand accounts.

## 3. Dense Embeddings (Transformers) & Continual Learning
**Current State:** The 292-dimension feature vector is handcrafted (stylometric, lexical, behavioural). The model is static and must be retrained from scratch.
**Future Work:** 
* Fuse our handcrafted features with dense embeddings from a pretrained transformer (like **BERT or RoBERTa**) to capture deeper semantic and contextual signals.
* Transition to an **online / continual-learning** setup, allowing the system to track an author whose writing style drifts over time without discarding previous knowledge.

## 4. Advanced Non-Text Signals & Multi-Lingual Support
**Current State:** The 136-word function list and 68-term slang lists are exclusively English. Non-English accounts contribute mostly zeros to the lexical block. Emojis and ASCII art are ignored.
**Future Work:** 
* Integrate an automated language-detection step.
* Build a dedicated visual-stylometry module to analyze multi-line ASCII art, Unicode emoji usage, and unique formatting habits.
* Move from a hardcoded 292-dimension database schema to a dynamic key-value feature registry so new features can be added without wiping the database.

## 5. Fully Automated CAPTCHA Solving
**Current State:** The Headless-to-Headful handover relies on a Human-In-The-Loop (HITL) to solve complex CAPTCHAs and login walls. 
**Future Work:** Integrate third-party OCR-based solvers or CAPTCHA-solving APIs to fully automate the pipeline at the cost of added complexity and risk.