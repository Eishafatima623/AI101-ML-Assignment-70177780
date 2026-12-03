# AI-101 Machine Learning Assignment — Three Data Modalities

| Student Name | Roll No. | Section | Course | Instructor |
|---|---|---|---|---|
| **Eisha Fatima** | **70177780** | **A** | AI-101 Introduction to Artificial Intelligence (Fall 2026) | Dr. Muhammad Awais |

Repository: https://github.com/Eishafatima623/AI101-ML-Assignment-70177780

## Graded Tasks (One Per Pool)

| Pool | Task ID & Title | Dataset | Executed Notebook | 2-Page Report PDF |
|---|---|---|---|---|
| **Pool A** (Numerical) | **A2** — Predicting Concrete Compressive Strength | UCI Concrete Strength (ID 165) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177780_A2_Report.pdf](A2_Concrete_Strength/report/70177780_A2_Report.pdf) |
| **Pool B** (Numerical + Text) | **B1** — Detecting Fraudulent Job Postings | Kaggle EMSCAD Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177780_B1_Report.pdf](B1_Fake_Job_Postings/report/70177780_B1_Report.pdf) |
| **Pool C** (Seq2Seq) | **C1** — English-to-Urdu Neural Machine Translation | OPUS-100 (`en-ur`) | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177780_C1_Report.pdf](C1_English_Urdu_Translation/report/70177780_C1_Report.pdf) |

## Bonus Tasks Completed So Far

| Pool | Task ID & Title | Dataset | Executed Notebook | 2-Page Report PDF |
|---|---|---|---|---|
| **Pool A** (Numerical) | **A1** — Breast Cancer Diagnosis | UCI / sklearn Breast Cancer Wisconsin | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177780_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177780_A1_Report.pdf) |

*(Remaining bonus tasks A3, B2, B3, C2, and C3 will be added in a follow-up update.)*

## How to Reproduce

1. Create a Python environment (Python 3.11+ recommended) and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Follow each task's `data/README.md` to obtain datasets not stored in GitHub (`B1` requires the Kaggle EMSCAD CSV; `A1`, `A2`, and `C1` fetch automatically via `scikit-learn` / `ucimlrepo` / Hugging Face `datasets`).
3. Open any task notebook and run all cells top-to-bottom (`SEED = 42` is fixed across all experiments).
4. LaTeX sources (`.tex`) and figure assets for every report are stored in `<TaskFolder>/report/source/` and compile with XeLaTeX / Tectonic.
