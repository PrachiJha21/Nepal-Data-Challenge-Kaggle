# Nepali Text Classification — Nepal Data Challenge 001

> **Context:** Originally completed ~2 years ago on Kaggle during my early exploration of NLP and text classification. Re-uploaded here to document my journey.

A baseline Natural Language Processing (NLP) notebook built for the **Nepal Data Challenge 001** Kaggle competition. The goal is to classify Nepali text sentences into predefined labels.

## 📊 Results
- **Competition:** Nepal Data Challenge 001 | Kaggle Engagement
- **Kaggle Submission:** `allagame - Version 6`
- **Public Score:** `0.54447`
- **Private Score:** `0.52525`
- **Test Predictions:** 1,856 sentences

## 🛠️ Approach
This notebook implements a classic, fast baseline for Nepali text classification:

1. **Data Loading & Cleaning**
   - Loaded `train.csv` (`text`, `label`) and `test_sen.csv` (`text`).
   - Handled missing values by replacing `NaN` text entries with empty strings.

2. **Feature Engineering**
   - Used `TfidfVectorizer` to convert raw Nepali text into numerical vectors.
   - Configured with `max_features=5000` and `ngram_range=(1, 2)` to capture both single words (unigrams) and two-word phrases (bigrams).

3. **Modeling**
   - Trained a `LogisticRegression(max_iter=1000)` classifier on the TF-IDF features.

4. **Prediction & Submission**
   - Generated predictions for the test set and validated that prediction count matched the test set length (1,856 rows).
   - Exported `submission.csv` using `utf-8` encoding to preserve Devanagari (Nepali) script.

## 📁 Repository Structure
- `nepali_text_classification.ipynb` — Main Kaggle notebook containing the full workflow and outputs.

## ⚠️ Notes
- Originally developed and executed inside the Kaggle environment; `/kaggle/input/...` paths are specific to Kaggle.
- Simple TF-IDF + Logistic Regression was used as a lightweight baseline.
- The Kaggle submission was originally named `allagame`; the notebook has been renamed for clarity in this repository.
