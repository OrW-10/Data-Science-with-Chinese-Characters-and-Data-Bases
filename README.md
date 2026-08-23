# Chinese Characters & Radicals Analysis

An extensive data science project analyzing the structural, semantic, and categorical properties of Chinese characters using database aggregation, web scraping, and machine learning models.

---

## 👥 Team Members
* **Or Waingortin**
* **Hadas Grossztein**
* **Eliana Haddad**

---

## 📌 Project Overview

In the Chinese language, characters are constructed from sub-graphical units called **radicals** rather than phonetic letters. Each radical carries an intrinsic meaning that provides valuable insights into the language's development and structure. Additionally, modern Chinese writing systems are split into **Traditional** and **Simplified** forms.

This project creates an integrated Chinese character database to explore:
1. **Category Prediction:** Predicting whether a character is Traditional, Simplified, or used in Both systems based on structural features.
2. **Structural vs. Semantic Analysis:** Finding correlations between character components and their underlying semantic meanings.
3. **Component Influence:** Mapping network and frequency metrics to identify the most influential radicals and components structurally.

---

## 📊 Data Sources & Pipeline

Because no single dataset fully captures character variants, pronunciations, and complete decompositions, data was combined across several sources:

### 1. Unihan Database (~40 MB)
* `RSIndex.txt`: Identified the top 50 most common radicals and their associated characters based on standard radical dictionary categorization.
* `Unihan_Variants.txt`: Extracted `kSimplifiedVariant` and `kTraditionalVariant` mappings to classify writing systems.
* `Unihan_Readings.txt`: Extracted character pronunciations and English definitions (`kDefinition`).
* `Unihan_IRGSources.txt`: Extracted dictionary radical IDs (`kRSUnicode`) and stroke counts (`kTotalStrokes`). Dict-radical apostrophes (`'`) were parsed to flag traditional vs. simplified base radicals.

### 2. Character Variant Extensions
* `TSCharacters.txt` & `STCharacters.txt` (~34 KB each): Resolved variant mappings for ~4,000 edge-case characters.
* **Wiktionary Scraping** (`wiktionary_cache.csv`, 47 KB): Scraped remaining uncategorized characters to minimize missing system labels.

### 3. Radical & Component Decomposition
* **HanziCraft Scraping** (`decomposition_scraping.csv`, 360 KB): Scraped radical breakdowns per character, with manual curation for edge cases.
* **Wikimedia Decomposition** (`wikimedia_decomposition.csv`, 730 KB): Parsed multi-level component decompositions across ~21,000 characters.
* **Radical Reference Data** (`Radicals_after_merge.csv`): Consolidated radical meanings and metadata sourced from YellowBridge and ArchChinese.

---

## 🛠 Methodology & Machine Learning

### Category Prediction (Simplified vs. Traditional vs. Both)
We framed the classification of a character's writing system as a supervised learning task (excluding "Unknown" entries).

* **Feature Engineering:**
  * `total_strokes`: Total stroke count of the character.
  * `is_simplified_radical`: Binary flag indicating if the dictionary radical is simplified.
  * `all_radicals`: One-hot encoded indicators for every sub-radical present in the character.
* **Modeling:** Trained **Decision Tree** and **Random Forest** classifiers.
* **Training & Hyperparameters:**
  * **Train/Test Split:** 70% training / 30% testing.
  * **Optimization:** Tuned via `GridSearchCV` using `f1_macro` to address class imbalances.
  * **Reproducibility:** Fixed `random_state` across model splits and evaluations.

---

## 💡 Key Results & Conclusions

* **High Classification Accuracy:** Machine learning models successfully predicted whether a character is Simplified, Traditional, or Both based primarily on stroke counts and radical compositions.
* **Community & Structural Clustering:** Categorized character networks into distinct structural communities, revealing structural-semantic ties.
* **Component Mapping:** Identified key high-frequency "building block" radicals that carry the highest structural influence across the Chinese lexicon.
