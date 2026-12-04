# Task 40 - Advanced Text Preprocessing

There is no review text in the data, so the text is the product **`title`**; sentiment classes come from the product rating (see the notebook header).

## Techniques
- **Domain-specific cleaning:** Unicode, marketing boilerplate (hot sale, free shipping, ...), years, size tags, units, price / percent tokens, spelling variants, protected multi-word fashion phrases (`off_shoulder`, `plus_size`, `v_neck`, ...), data-driven phrase suggestions (PMI)
- **NER filtering (spaCy):** always drops DATE / TIME / CARDINAL / MONEY / PERCENT / QUANTITY / ORDINAL, drops geography (GPE / LOC / NORP), and drops brand-type entities (ORG / PERSON / PRODUCT / WORK_OF_ART) only when the word is rare in the corpus and not fashion vocabulary. Runs on case-normalised text because Title Case makes NER label whole titles as entities (measured in the notebook)
- **POS-aware stop-word removal:** function words removed; stop-list words used as NOUN / ADJ (`top`, `back`, `front`, `side`, `bottom`) and negations / intensifiers kept; stop-list verbs removed
- **POS-aware lemmatization vs Snowball stemming**, ultra-common domain words removed (> 50% of titles)
- **Ablation:** TF-IDF + logistic regression CV AUC for six preprocessing variants

## Setup
`pip install spacy nltk` then `python -m spacy download en_core_web_sm`

## Outputs
- `data/processed/womens_clothing_text_clean.csv` (title, cleaned variants, entity and POS counts, rating, recommended flag)
- `reports/task_40_preprocessing_stats.csv`, `task_40_ner_entities.csv`, `task_40_pos_stopword_comparison.csv`, `task_40_domain_cleaning_rules.csv`, `task_40_analysis_status.csv`
