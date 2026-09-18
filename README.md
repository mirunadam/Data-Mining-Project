# Nutritional Impacts on Women's Hormonal Health: A Data Mining Study

**Authors:** Damșa Andra-Miruna, Tămășilă Mara

## Abstract

This project examines the relationship between nutrition and three endocrine conditions affecting women's health: Polycystic Ovary Syndrome (PCOS), Menopause, and Hashimoto's Thyroiditis. A corpus of peer-reviewed abstracts is collected directly from PubMed and analyzed using natural language processing and machine learning techniques, including TF-IDF feature extraction, topic modelling, a content-based recommendation system, and supervised classification. The goal is to identify condition-specific linguistic and nutritional patterns in the medical literature and to evaluate how well these patterns can be used to predict a condition from text alone.

## Data Collection

Abstracts are retrieved programmatically from the PubMed database using the NCBI E-utilities API via the `Biopython` library, rather than through HTML scraping. This ensures reproducible, structured access to peer-reviewed metadata. Queries combine each condition with nutrition-related terms, and articles are fetched in batches to comply with NCBI rate limits.

## Methodology

1. **Preprocessing.** Abstracts are lowercased, tokenized, stripped of stopwords, and lemmatized using `NLTK` to standardize the text before analysis.
2. **Feature Engineering.** Text is vectorized with TF-IDF using n-grams (1–3) to capture clinically meaningful multi-word terms.
3. **Exploratory Data Analysis.** Frequency analysis of bigrams and trigrams per condition, together with publication trends over the past decade, is used to validate the corpus and identify condition-specific vocabulary.
4. **Topic Modelling.** Latent Dirichlet Allocation (LDA) is applied to the corpus without condition labels, to test whether unsupervised methods independently recover the same groupings.
5. **Recommendation System.** A content-based retrieval function returns the most relevant abstracts for a given free-text patient profile, using cosine similarity in TF-IDF space.
6. **Supervised Classification.** Logistic Regression and Random Forest classifiers are trained to predict condition from abstract text, each tuned over a small parameter grid and evaluated on a held-out test set using macro-averaged precision, recall, and F1-score.

## Results

- TF-IDF analysis confirms that each condition is associated with a distinct dietary vocabulary (e.g., *insulin resistance* for PCOS, *selenium* for Hashimoto's, *plant-based diet* for Menopause). LDA, applied without access to condition labels, independently recovers the same groupings, suggesting these distinctions are an organic property of the literature rather than an artifact of the search queries.
- Logistic Regression achieved a macro F1-score of 90%, compared to 88% for Random Forest. This is attributed to the high-dimensional, sparse nature of the TF-IDF feature space, which favors linear models capable of weighting all terms simultaneously.
- Logistic Regression additionally offers direct interpretability through odds ratios; for example, the presence of "selenium" was found to increase the odds of a Hashimoto's classification by a factor of approximately 15. Random Forest's feature importances indicate which terms matter but not the direction of their effect.
- Publication trends over the last decade reveal uneven research attention across the three conditions, pointing to a possible gap in nutritional research for certain areas.

## Repository Structure

```
Data-Mining-Project/
├── DM_notebook.ipynb      Full analysis pipeline: data collection, preprocessing, modelling, and evaluation
├── DM_presentation.pdf    Summary presentation of the project
└── README.md
```

## Context

This project was completed as coursework for a Data Mining course.
