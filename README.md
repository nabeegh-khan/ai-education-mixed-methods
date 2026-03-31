# AI in the Classroom: Triangulating Survey Data with Online Student Discourse

**A Mixed-Methods Analysis of Student AI Perceptions**

![Python](https://img.shields.io/badge/Python-3.12-blue) ![BERTopic](https://img.shields.io/badge/BERTopic-NLP-green) ![VADER](https://img.shields.io/badge/VADER-Sentiment-orange) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

> **Personal portfolio project — not affiliated with the University of Toronto or any of its programs.**
> Author: Nabeegh Khan | MEng Candidate, Electrical & Computer Engineering, University of Toronto | March 2026

---

## Overview

This project investigates how students' self-reported perceptions of AI in education compare with the themes, sentiments, and concerns they express organically in online communities. A **convergent-parallel mixed-methods design** integrates:

- **Quantitative survey analysis** of two published datasets (n=534 + n=91) using chi-square, ANOVA, Cronbach's alpha, and ordinal logistic regression
- **NLP analysis** of 465 Reddit posts using VADER sentiment scoring, BERTopic topic modelling, and spaCy PhraseMatcher qualitative coding
- **Mixed-methods integration** via a convergence matrix, Mann-Whitney U tests, and a joint display table

**Core research question:** How do students' self-reported perceptions of AI in education compare with the themes and sentiments they express organically in online communities — and what does triangulation reveal that neither source captures alone?

---

## Key Finding: The Utility Paradox

![Summary Figure](output/figures/fig12_summary_composite.png)

Surveys show students rate AI as highly effective (Mendeley PE mean=3.05/5; Kaggle utility mean=7.44/10). Yet the second most discussed Reddit topic — **AI Tools in Academic Writing** — carries the **lowest sentiment of any topic cluster (mean=0.155)**. Students endorse AI in the abstract while expressing significant ambivalence in context.

---

## Methodology Flowchart

```
Data Collection (Notebook 01)
├── Reddit API (.json endpoint) ──→ 465 posts, 6 subreddits
├── Mendeley survey dataset ──────→ 534 respondents, 40 Likert items
└── Kaggle survey dataset ────────→ 91 respondents, 17 closed-ended items
        │
        ▼
Quantitative Analysis (Notebook 02)          NLP Analysis (Notebook 03)
├── Descriptive statistics                   ├── spaCy preprocessing
├── Cronbach's alpha (pingouin)              ├── VADER sentiment scoring
├── Chi-square tests (scipy)                 ├── BERTopic topic modelling
├── One-way ANOVA + Tukey HSD                └── PhraseMatcher qual. coding
└── Ordinal logistic regression
        │                                             │
        └──────────────────┬───────────────────────┘
                           ▼
              Mixed-Methods Integration (Notebook 04)
              ├── Convergence matrix
              ├── Mann-Whitney U tests
              └── Joint display table
```

---

## Results Summary

### Survey Findings (Mendeley, n=534)

| Subscale | Mean | SD | Cronbach's α |
|----------|------|----|--------------|
| Perceived Effectiveness | 3.05 | 0.58 | 0.957 (Excellent) |
| Motivation to Use AI | 2.75 | 0.65 | 0.859 (Good) |
| Attitude Toward Use | 2.87 | 0.62 | 0.834 (Good) |
| Current Usage | 2.46 | 0.66 | 0.713 (Acceptable) |
| Actual Use Pattern | 2.67 | 0.57 | 0.672 (Questionable) |

**Ordinal regression key result:** Attitude Toward Use is the dominant predictor of AI adoption intention (OR=8.32, p<0.001), far exceeding Current Usage (OR=0.96, ns). Attitude drives intention — not usage frequency.

### Reddit NLP Findings (n=465 posts)

![Convergence Matrix](output/figures/fig10_convergence_matrix.png)

| Code | Posts | % | Mean Sentiment |
|------|-------|---|----------------|
| Academic Integrity | 134 | 28.8% | 0.389 |
| Learning Enhancement | 39 | 8.4% | 0.795 |
| Job Displacement | 31 | 6.7% | 0.762 |
| Privacy Concerns | 19 | 4.1% | 0.672 |

Academic Integrity posts show significantly lower sentiment than all other code groups (p<0.01, medium effect size).

### Convergence Matrix Summary

| Survey Theme | Reddit Theme | Relationship |
|---|---|---|
| Academic Integrity Concerns | Academic Integrity (n=134) | **Converge** |
| Learning Enhancement | Learning Enhancement (n=39) | **Converge** |
| Job Displacement Fears | Job Displacement (n=31) | **Converge** |
| AI Utility & Effectiveness | AI Tools in Academic Writing (sentiment=0.155) | **Diverge** |
| — | Educator Policy & Guidelines (n=37) | **Complement** (Reddit-only) |

---

## Repository Structure

```
ai-education-mixed-methods/
├── data/
│   ├── raw/                        # Original collected data
│   │   ├── reddit_raw.csv          # 465 Reddit posts
│   │   ├── kaggle_survey.csv       # 91-respondent survey
│   │   └── mendeley_survey.xlsx    # 534-respondent survey
│   └── processed/                  # Cleaned, analysis-ready data
│       ├── reddit_processed.csv
│       ├── reddit_nlp.csv          # With VADER scores + topic labels
│       ├── kaggle_closed.csv
│       └── mendeley_processed.csv
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_quantitative_analysis.ipynb
│   ├── 03_nlp_analysis.ipynb
│   └── 04_integration_and_visualization.ipynb
├── output/
│   ├── figures/                    # 12 figures at 300 DPI
│   └── reports/
│       ├── technical_report.docx
│       └── joint_display_table.csv
├── src/                            # Utility scripts
├── docs/                           # Additional documentation
└── README.md
```

---

## Figures

| Figure | Description |
|--------|-------------|
| fig01 | Mendeley subscale means with error bars |
| fig02 | Gender × subscale response heatmap |
| fig03 | Subscale means by field of study (boxplot) |
| fig04 | Ordinal regression odds ratio plot |
| fig05 | Kaggle Spearman correlation heatmap |
| fig06 | Kaggle gender differences in AI perceptions |
| fig07 | VADER sentiment distribution + by subreddit |
| fig08 | BERTopic topic distribution + sentiment by topic |
| fig09 | PhraseMatcher qualitative code frequencies |
| fig10 | Convergence matrix |
| fig11 | Sentiment by qualitative code group (violin plot) |
| fig12 | Summary composite figure (4-panel) |

---

## Reproduction Instructions

### 1. Clone the repository

```
git clone https://github.com/nabeegh-khan/ai-education-mixed-methods.git
cd ai-education-mixed-methods
```

### 2. Create the conda environment

```
conda create -n ai-edu-mm python=3.12 -y
conda activate ai-edu-mm
conda install pytorch torchvision torchaudio cpuonly -c pytorch -y
pip install requests pandas numpy scipy statsmodels pingouin spacy nltk bertopic sentence-transformers umap-learn hdbscan scikit-learn matplotlib seaborn plotly jupyter ipykernel openpyxl
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('vader_lexicon')"
```

> **Note on PyTorch:** Always install via conda with `cpuonly` flag before other packages. Do not use `pip install torch` on Windows — it causes DLL errors with BERTopic.

### 3. Download datasets manually

- **Kaggle:** [Students' Perceptions of AI in Education](https://www.kaggle.com/datasets/gianinamariapetrascu/survey-on-students-perceptions-of-ai-in-education) → rename to `kaggle_survey.csv` → place in `data/raw/`
- **Mendeley:** [AI Adoption in Higher Education](https://data.mendeley.com/datasets/b89t4x2c2y/1) → rename to `mendeley_survey.xlsx` → place in `data/raw/`

### 4. Run notebooks in order

```
jupyter notebook
```

Run notebooks 01 → 02 → 03 → 04 in sequence. Each notebook saves outputs to `data/processed/` and `output/figures/` for use by subsequent notebooks.

> **Runtime note:** Notebook 01 Reddit collection takes ~20 minutes. Notebook 03 BERTopic embedding generation takes ~5 minutes on CPU.

---

## Tech Stack

| Category | Libraries |
|----------|-----------|
| Data collection | `requests`, `pandas` |
| Statistical analysis | `scipy.stats`, `statsmodels`, `pingouin` |
| NLP | `spaCy`, `nltk (VADER)`, `BERTopic`, `sentence-transformers` |
| Dimensionality reduction | `umap-learn`, `hdbscan` |
| Visualization | `matplotlib`, `seaborn`, `plotly` |
| Environment | Python 3.12, conda, Jupyter Notebook |

---

## Skills Demonstrated

- **Mixed-methods research design** (convergent-parallel, convergence matrix, joint display table)
- **Survey data analysis** (Cronbach's alpha, chi-square, ANOVA with effect sizes, ordinal logistic regression)
- **NLP pipeline** (VADER sentiment, BERTopic topic modelling, spaCy PhraseMatcher qualitative coding)
- **API data collection** (Reddit .json endpoint, rate limiting, retry logic, deduplication)
- **Statistical testing** (Mann-Whitney U, Tukey HSD post-hoc, Spearman correlation)
- **Data visualization** (12 publication-quality figures at 300 DPI)
- **Academic writing** (2,800-word technical report with literature review)

---

## Limitations

- Reddit corpus collected by search relevance (not random sampling) — selection bias toward high-engagement posts
- Mendeley dataset drawn from Indonesian universities only; Kaggle from Romanian students — limited generalisability
- VADER compound scores saturate at ±1.0 on long concatenated texts — median is more reliable than mean
- PhraseMatcher qualitative coding may produce false positives on general AI terminology
- AUP subscale reliability borderline (α=0.672) — findings involving AUP interpreted cautiously

---

## AI Assistance Disclosure

This project was completed with Claude (Anthropic) as a coding and analytical partner. Claude assisted with Python code generation across four Jupyter notebooks. All analytical decisions, interpretations, and written content reflect the author's own intellectual work. The use of AI assistance is intentional and transparent, consistent with the project's subject matter.

---

## Contact

**Nabeegh Khan**
MEng Candidate, Electrical & Computer Engineering, University of Toronto
nabeegh.as.khan@gmail.com
[github.com/nabeegh-khan](https://github.com/nabeegh-khan)

---

*This is a personal portfolio project and is not affiliated with the University of Toronto or any of its programs.*
