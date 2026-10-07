# MMFIC Methodology & ML Architecture

The core innovation of the MMFIC (Multi-Modal Forum Identity Correlation) framework is its ability to mathematically correlate anonymous users across different forums using Machine Learning, rather than relying on IP addresses or email leaks. 

Instead of tracking *who* the user is, the engine tracks *how* the user behaves. It does this by compiling a massive mathematical "Fingerprint" for each user based on five distinct feature categories.

## 1. Feature Extraction Engineering
When the Trowler subsystem finishes acquiring a user's timeline, the data is passed to `features.py`, which generates a high-dimensional vector for the user utilizing the following metrics:

### A. Stylometric Features (Syntax & Structure)
Every individual has subconscious typing habits. The engine calculates:
* Average word and sentence lengths.
* **Vocabulary Richness:** Type-Token Ratio (TTR) and Hapax Legomena (how often they use completely unique words).
* **Punctuation & Capitalization Rates:** Ratios of commas, ellipses, exclamation marks, and title-cased words per 100 words.

### B. Lexical Features (Word Choice & Slang)
* **Function Word Frequencies:** Tracks the usage rates of specific conjunctions, pronouns, and prepositions (which are highly unique to individuals and rarely faked).
* **Slang & Darkweb Lexicon:** Calculates the frequency of specific subculture slang and special characters.

### C. Behavioral & Temporal Features (Timeprints)
* **Post Length Stats:** Variance and standard deviation of how long their posts typically are.
* **Hour-of-Day Timeprints:** By normalizing timestamps, the engine builds a "Timeprint" array representing the user's active hours, which is highly indicative of their geographic timezone and sleep schedule.

### D. Semantic Topic Modeling (LDA)
* **Latent Dirichlet Allocation (LDA):** The engine trains an LDA model over the corpus to identify latent discussion topics. It then generates a probability distribution for the user, representing *what* they talk about (e.g., 40% malware, 50% OSINT, 10% crypto).

### E. Spatial Activity (Subforum Distribution)
* Tracks the specific URLs and board categories the user frequents, creating a localized geographic footprint of their digital activity.

---

## 2. The Identity Correlation Pipeline
Once a user's raw text is converted into this high-dimensional mathematical fingerprint, it is stored in `fingerprints.db` (SQLite). 

When an analyst initiates a **1-to-1** or **One-vs-All** comparison, the MMFIC engine executes the following pipeline:
1. **Standardization:** The raw feature vectors are scaled using `StandardScaler` to ensure metrics with wildly different ranges (like word counts vs. TTR ratios) are weighted equally.
2. **Similarity Scoring:** The engine utilizes **Cosine Similarity** across the scaled, high-dimensional vectors to calculate the exact distance between two users' linguistic profiles. 
3. **Thresholding:** A proprietary scoring algorithm interprets the cosine distance. A score above `85%` indicates a statistically significant linguistic overlap, strongly suggesting the two pseudonyms are operated by the same human.