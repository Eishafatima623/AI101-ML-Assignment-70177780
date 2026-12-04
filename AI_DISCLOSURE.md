# AI Use Disclosure

All experiments, notebooks, figures, and 2-page reports in this repository were executed and verified locally by me (Eisha Fatima, Roll No. 70177780), and I take full responsibility for this work.

## Task A1 — Breast Cancer Diagnosis (Bonus, Pool A)
I used an AI coding assistant (Antigravity / Gemini) for structuring the scikit-learn cross-validation pipelines, screening threshold sweep ($\text{recall}\ge 0.95$), collinearity pruning check, and report text (`70177780_A1_Report.tex`). I verified this content by executing `A1_notebook.ipynb` locally from top to bottom and checking every metric, coefficient, and confusion count directly against the notebook outputs.

## Task A2 — Predicting Concrete Compressive Strength (Graded, Pool A)
I used an AI coding assistant (Antigravity / Gemini) for structuring the scikit-learn pipelines, deduplication, EDA, engineered feature comparison (`Water/Cement` and `log(Age)`), 5-fold CV tuning, error analysis, and `70177780_A2_Report.tex`. I verified this content by executing `A2_notebook.ipynb` locally from top to bottom and checking every reported metric, hyperparameter, and error case directly against the notebook outputs.

## Task A3 — Dry Bean Variety Recognition (Bonus, Pool A)
I used an AI coding assistant (Antigravity / Gemini) for implementing deduplication, multicollinearity heatmap analysis, `None` vs. `'balanced'` class-weight comparisons, PCA dimensionality experiments (`k=2,4,8,16`), and `70177780_A3_Report.tex`. I verified this content by executing `A3_notebook.ipynb` locally from top to bottom and checking every macro-F1 score, confusion matrix, and PCA curve directly against the notebook outputs.

## Task B1 — Detecting Fraudulent Job Postings (Graded, Pool B)
I used an AI coding assistant (Antigravity / Gemini) for structuring the `ColumnTransformer` feature pipeline fusing missingness indicators, metadata, and TF-IDF uni-/bi-grams, validation threshold tuning, modality ablations, and `70177780_B1_Report.tex`. I verified this content by executing `B1_notebook.ipynb` locally from top to bottom and checking every reported metric, feature coefficient, and false-positive example directly against the notebook outputs.

## Task B2 — Wine Critic-Score Prediction (Bonus, Pool B)
I used an AI coding assistant (Antigravity / Gemini) for implementing review deduplication, `log(price)`/metadata/TF-IDF feature fusion, Ridge/LightGBM/SVD ablations, residual diagnostics, and `70177780_B2_Report.tex`. I verified this content by executing `B2_notebook.ipynb` locally from top to bottom and checking every RMSE, $R^2$, TF-IDF coefficient, and error case directly against the notebook outputs.

## Task B3 — Clothing Review Star Rating (Bonus, Pool B)
I used an AI coding assistant (Antigravity / Gemini) for implementing leakage-free feature engineering (excluding `Recommended IND`), class-weighting comparisons, 5-class vs. 3-class sentiment re-framing, and `70177780_B3_Report.tex`. I verified this content by executing `B3_notebook.ipynb` locally from top to bottom and checking every macro-F1, MAE, and confusion matrix directly against the notebook outputs.

## Task C1 — English-to-Urdu Neural Machine Translation (Graded, Pool C)
I used an AI coding assistant (Antigravity / Gemini) for implementing OPUS-100 cleaning filters, SentencePiece BPE tokenization, length-bucketed PyTorch BiGRU + Luong attention training, greedy vs. beam ($k=4$) decoding, MarianMT evaluation, and `70177780_C1_Report.tex`. I verified this content by executing `C1_notebook.ipynb` locally from top to bottom and checking all sacreBLEU, chrF, loss curves, attention heat-maps, and translation examples directly against the notebook outputs.

## Task C2 — Abstractive News Summarisation (Bonus, Pool C)
I used an AI coding assistant (Antigravity / Gemini) for implementing XSum split sampling, novel-bigram analysis, Lead-1 baseline, BiGRU + Luong attention training, T5-small fine-tuning, beam decoding (`no_repeat_ngram_size=3`), and `70177780_C2_Report.tex`. I executed `C2_notebook.ipynb` locally from top to bottom and manually verified every ROUGE metric, loss curve, qualitative example, and 20-summary hallucination check against notebook outputs.

## Task C3 — Image Captioning (Bonus, Pool C)
I used an AI coding assistant (Antigravity / Gemini) for implementing image-level Flickr8k splitting, CNN feature caching (ResNet-50 and EfficientNet-B0), Merge-LSTM training/beam-search decoding, BLEU/diversity checks, and `70177780_C3_Report.tex`. I verified this content by executing `C3_notebook.ipynb` locally from top to bottom and checking every Corpus BLEU-1..4 score, distinct-word count, and example image caption directly against the notebook outputs.

## Repository
I used an AI coding assistant (Antigravity / Gemini) to organize the repository layout, `.gitignore`, `requirements.txt`, `data/README.md` files, and `README.md`. I verified all paths, notebook outputs, git history, and compiled 2-page PDF reports locally.
