# AI-101 Machine Learning Assignment — Three Data Modalities

| Student Name | Roll No. | Section | Course | Instructor |
|---|---|---|---|---|
| **Eisha Fatima** | **70177780** | **A** | AI-101 Introduction to Artificial Intelligence (Fall 2026) | Dr. Muhammad Awais |

Repository: https://github.com/Eishafatima623/AI101-ML-Assignment-70177780  
AI Disclosure: [AI_DISCLOSURE.md](AI_DISCLOSURE.md)

## Graded Tasks (One Per Pool)

| Pool | Task ID & Title | Dataset | Key Result (Test Set) | Executed Notebook | 2-Page Report PDF |
|---|---|---|---|---|---|
| **Pool A** (Numerical) | **A2** — Predicting Concrete Compressive Strength | UCI Concrete Strength (ID 165) | Gradient Boosting RMSE `4.15 MPa` (`R² = 0.942`) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177780_A2_Report.pdf](A2_Concrete_Strength/report/70177780_A2_Report.pdf) |
| **Pool B** (Mixed) | **B1** — Detecting Fraudulent Job Postings | Kaggle EMSCAD Job Postings | LightGBM Fraud-F1 `0.8655` (`PR-AUC = 0.9287`) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177780_B1_Report.pdf](B1_Fake_Job_Postings/report/70177780_B1_Report.pdf) |
| **Pool C** (Seq2Seq) | **C1** — English-to-Urdu Neural Machine Translation | OPUS-100 (`en-ur`) | MarianMT `24.90` BLEU / `42.41` chrF (`3.86` GRU short beam) | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177780_C1_Report.pdf](C1_English_Urdu_Translation/report/70177780_C1_Report.pdf) |

## Bonus Tasks (All 6 Completed)

| Pool | Task ID & Title | Dataset | Key Result (Test Set) | Executed Notebook | 2-Page Report PDF |
|---|---|---|---|---|---|
| **Pool A** (Numerical) | **A1** — Breast Cancer Diagnosis | UCI / sklearn Breast Cancer Wisconsin | RBF SVM F1 `0.9756`, Recall `0.9524`, ROC-AUC `0.9960` | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177780_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177780_A1_Report.pdf) |
| **Pool A** (Numerical) | **A3** — Dry Bean Variety Recognition | UCI Dry Bean (ID 602) | RBF SVM Macro-F1 `0.9341` (`92.08%` acc; `k=8` PCA matches) | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177780_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70177780_A3_Report.pdf) |
| **Pool B** (Mixed) | **B2** — Wine Critic-Score Prediction | Kaggle Wine Reviews | Ridge Regression RMSE `1.494` pts (`R² = 0.7665`) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177780_B2_Report.pdf](B2_Wine_Reviews/report/70177780_B2_Report.pdf) |
| **Pool B** (Mixed) | **B3** — Clothing Review Star Rating | Women's E-Commerce Clothing Reviews | Balanced LogReg 5-class Macro-F1 `0.4896`; 3-class `0.6499` | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177780_B3_Report.pdf](B3_Clothing_Reviews/report/70177780_B3_Report.pdf) |
| **Pool C** (Seq2Seq) | **C2** — Abstractive News Summarisation | XSum (`EdinburghNLP/xsum`) | T5-small Beam `k=2` ROUGE-1 `24.93` / R-2 `5.36` / R-L `18.69` | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177780_C2_Report.pdf](C2_News_Summarisation/report/70177780_C2_Report.pdf) |
| **Pool C** (Seq2Seq) | **C3** — Image Captioning (CNN + LSTM) | Flickr8k (`adityajn105/flickr8k`) | ResNet-50 Merge + Beam `k=3` BLEU-1 `60.74`, BLEU-4 `20.27` | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177780_C3_Report.pdf](C3_Image_Captioning/report/70177780_C3_Report.pdf) |

## How to Reproduce

1. Create a Python environment (Python 3.11+ recommended) and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Follow each task's `data/README.md` to obtain datasets not stored in GitHub (`B1`, `B2`, `B3`, and `C3` download from Kaggle; `A1`, `A2`, `A3`, `C1`, and `C2` fetch automatically via `scikit-learn` / `ucimlrepo` / Hugging Face `datasets`).
3. Open any task notebook and run all cells top-to-bottom (`SEED = 42` is fixed across all 9 experiments).
4. LaTeX sources (`.tex`) and figure assets for every report are stored in `<TaskFolder>/report/source/` and compile with XeLaTeX / Tectonic.
