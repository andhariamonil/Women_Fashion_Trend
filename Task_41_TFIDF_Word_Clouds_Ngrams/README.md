# Task 41 - TF-IDF Word Clouds with Bigram / Trigram Analysis

There is no review text in the data, so the text is the product **`title`**; sentiment classes come from the product rating (see the notebook header).

Positive = top 30% rating, negative = bottom 30% (products with >= 20 ratings); the middle is excluded.

## Method
- TF-IDF over unigrams, bigrams and trigrams of the Task 40 cleaned titles; class weight = mean TF-IDF of the term in that class
- **Dynamic neutral-term removal:** log-odds z-score per term, chance level from a 500-shuffle label-permutation null, FDR-corrected p-values, plus removal of generic terms (> 40% of titles). If nothing beats chance the clouds are labelled *exploratory*
- Clouds: raw-frequency baseline, TF-IDF, TF-IDF x distinctiveness, bigram and trigram clouds (NPMI cohesion filter), diverging bar chart of top phrases, bigram networks
- Split-half reproducibility check of the term scores

## Setup
`pip install wordcloud networkx`

## Outputs
- `data/processed/womens_clothing_text_polarity_lexicon.csv`
- `reports/task_41_term_weights.csv`, `task_41_ngram_weights.csv`, `task_41_class_summary.csv`, `task_41_analysis_status.csv`
- `reports/figures/task_41_*.png` (every word cloud)
