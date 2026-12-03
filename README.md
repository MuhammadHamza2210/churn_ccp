# Telecom Customer Churn: Evidence-Based Analysis and Baseline Prediction

Complex Computing Problem for **Introduction to Data Science (CSC-487)**, BSCS Semester 6, Fall 2026.

**Group members:**

| Name | Enrollment no. |
|---|---|
| Muhammad Hamza | 02-134241-027 |
| Abdullah | 02-134241-096 |
| Rahoul Kumar | 02-134241-021 |

**Instructor:** Ms. Soomal Fatima · Bahria University Karachi Campus, Department of Computer Science

## Deliverables

| Item | File |
|---|---|
| PDF report (10 pages, references on page 10) | [`report/Report_Muhammad_Hamza_Abdullah.pdf`](report/Report_Muhammad_Hamza_Abdullah.pdf) |
| Research task: background review | [`report/Research_Task_Muhammad_Hamza_Abdullah.pdf`](report/Research_Task_Muhammad_Hamza_Abdullah.pdf) |
| Demo video (4 min 40 s, narrated screen recording of the notebook) | [`video/Demo_Video_Telecom_Churn.mp4`](video/Demo_Video_Telecom_Churn.mp4) |
| Notebook (run with *Restart & Run All*) | [`telco_churn_analysis.ipynb`](telco_churn_analysis.ipynb) |

The notebook audits a telecom churn dataset, explores why customers leave, builds two baseline classifiers
(Logistic Regression and KNN) and gives a recommendation with its limits.

## Folder layout

```
churn_ccp/
├── telco_churn_analysis.ipynb   <- the whole analysis (run this)
├── report/                      <- PDF report and research task
├── video/                       <- demo video
├── requirements.txt
├── README.md
├── data/                        <- the CSV (CC BY 4.0, see below)
└── outputs/                     <- created by the notebook
    ├── figures/                 <- 14 PNG figures used in the report
    └── *.csv                    <- every table used in the report (22 tables)
```

## 1. Get the data

The notebook expects `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`. A copy is included in this repository, as the CC BY 4.0 licence allows with credit. To fetch it yourself, use either source below.

- **Dataset:** Telco Customer Churn, a public IBM sample dataset about a fictional telecom company
  (7,043 customers, 21 columns).
- **Where to download:** the Kaggle dataset "Telco Customer Churn", or the Hugging Face copy
  `scikit-learn/churn-prediction`.
- **Licence:** CC BY 4.0 as listed on the Hugging Face page (`scikit-learn/churn-prediction`), which says the data
  comes from IBM Sample Datasets. CC BY needs credit, so the report cites that page. If you download from Kaggle
  instead, read the licence on the Kaggle page and cite that page too.
- If the data is not in `data/`, the notebook looks next to itself and in `/content` (Google Colab). On Colab it
  will also ask you to upload the file.

## 2. Install and run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook telco_churn_analysis.ipynb
```

In Jupyter choose **Kernel → Restart & Run All**. It takes about two minutes.
On Google Colab: upload the notebook, run all cells and upload the CSV when asked.

Everything random uses `RANDOM_STATE = 42`, so a second run gives the same numbers.
Small differences in the last digit are possible with other library versions.

## 3. What the notebook contains

| Assignment module | Notebook section |
|---|---|
| Module 1: problem definition, data dictionary, workflow diagram | 1 |
| Module 3: data audit, cleaning, split, preprocessing and comparing choices | 2, 3, 5 |
| Module 2: statistical reasoning, hypotheses, leakage | 4 |
| Module 4: EDA and 5+ plots | 4 |
| Module 5: Logistic Regression and KNN, CV comparison, metrics, per-class report, error analysis | 6, 7 |
| Module 6: interpretation, recommendation, limitations | 8 |
| Requirements checklist (brief item → notebook section) | 10 |

## 4. Design decisions in one place

- **Split first.** A stratified 80/20 split happens before anything is learned. The test set is used once (Section 7).
- **No leakage.** The imputer, scaler, encoder, feature scores, K and threshold are fitted on training data only,
  inside a scikit-learn `Pipeline`.
- **Missing `TotalCharges`:** 11 blank entries (new customers, tenure 0) are filled with 0.
- **Compared choices (5-fold CV on train):** missing-value fix, scaling, odd category levels, class weights.
- **Metrics:** confusion matrix, precision, recall, F1, ROC-AUC and PR-AUC, a per-class report, a cross-validated
  comparison of the two final pipelines before the test set, and bootstrap confidence intervals.
- **Business threshold:** chosen from out-of-fold training predictions under stated (made-up) cost assumptions.

## 5. Outside code and tools

- Python, Pandas, NumPy, SciPy, Matplotlib and scikit-learn, as allowed by the assignment.
- No code was copied from tutorials or other repositories.
- **AI assistant:** Claude (Anthropic, https://claude.ai) was used to search for and retrieve the research sources
  cited in the report and the research task, to help refine and extend parts of the notebook (for example the
  cross-validation comparison in Section 6.6, the per-class report in Section 7.1b and code-quality fixes), and to help
  edit and format the report, the README and the demo video (audio clean-up and captions). The analysis was designed,
  run and checked by the group. Claude is cited as reference [13] in the report.

## 6. Limits

The data is a made-up sample, a single snapshot with no dates. The cost numbers in Section 6.5 are assumptions.
See Section 8.3 of the notebook for the full list.
