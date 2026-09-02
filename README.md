# AI in the classroom: survey data vs online student discourse

A convergent mixed-methods study comparing what students say about AI in surveys against what they say organically in online communities, to see what triangulation reveals that neither source shows alone.

**TL;DR.** Surveys rate AI in education highly (perceived effectiveness 3.05/5, utility 7.44/10), but on Reddit the AI-in-academic-writing topic carries the lowest sentiment of any cluster (0.155). Students endorse AI in the abstract and are much more ambivalent in context. This "utility paradox" only shows up when you put the two data sources side by side.

## Question

How do students' self-reported perceptions of AI in education compare with the themes and sentiments they express in online communities, and what does combining the two reveal that either one misses?

## Data

- **Two published survey datasets:** a Mendeley set (n=534, 40 Likert items) and a Kaggle set (n=91, 17 closed-ended items).
- **465 Reddit posts** across 6 subreddits, collected via the Reddit JSON endpoint.

## Approach

A convergent-parallel design: analyze the quantitative and qualitative strands separately, then integrate them.

```
Reddit (465 posts)      Mendeley (n=534)      Kaggle (n=91)
       │                       │                    │
   NLP strand           quantitative strand ────────┘
   - VADER sentiment     - Cronbach's alpha
   - BERTopic topics     - chi-square, ANOVA + Tukey
   - spaCy PhraseMatcher - ordinal logistic regression
     (deductive, automated)
       └───────────┬───────────┘
        integration: convergence matrix,
        Mann-Whitney U, joint display
```

## Results

![Summary](output/figures/fig12_summary_composite.png)
*Four-panel summary across the survey and Reddit strands.*

**Survey (Mendeley, n=534).** Subscale reliabilities run from excellent to questionable:

| Subscale | Mean | SD | Cronbach's α |
|---|---|---|---|
| Perceived effectiveness | 3.05 | 0.58 | 0.957 |
| Motivation to use AI | 2.75 | 0.65 | 0.859 |
| Attitude toward use | 2.87 | 0.62 | 0.834 |
| Current usage | 2.46 | 0.66 | 0.713 |
| Actual use pattern | 2.67 | 0.57 | 0.672 |

Ordinal regression: attitude toward use is the dominant predictor of adoption intention (OR=8.32, p<0.001), far ahead of current usage (OR=0.96, ns). Attitude drives intention, not how often someone already uses AI.

![Ordinal regression odds ratios](output/figures/fig04_ordinal_regression.png)
*Odds ratios from the ordinal logistic regression.*

**Reddit (n=465).** Four deductive codes were applied automatically with spaCy PhraseMatcher against pre-defined phrase dictionaries, alongside inductive BERTopic clusters. No posts were hand-coded; the codes are keyword matches, not human judgments.

| Code | Posts | Mean sentiment | Median sentiment |
|---|---|---|---|
| Academic integrity | 134 (28.8%) | 0.389 | 0.920 |
| Learning enhancement | 39 (8.4%) | 0.795 | 0.983 |
| Job displacement | 31 (6.7%) | 0.762 | 0.987 |
| Privacy concerns | 19 (4.1%) | 0.672 | 0.990 |
| Uncoded (baseline) | 264 | 0.611 | 0.933 |

Mann-Whitney U puts academic-integrity sentiment significantly below every other code group (vs learning enhancement, U=1832, p=0.005, r=0.299). Both the mean and the median are reported because VADER's compound score saturates on long concatenated posts: the medians all sit above 0.9 and compress the differences, so the means separate the groups better here even though the medians are the more robust statistic in general.

**Integration.** Survey and Reddit themes mostly converge (academic integrity, learning enhancement, job displacement all appear in both), but diverge on utility: surveys call AI effective while the academic-writing discourse is the most negative topic. Educator policy shows up only on Reddit, so it complements rather than converges.

![Convergence matrix](output/figures/fig10_convergence_matrix.png)
*Where the survey and Reddit themes converge, diverge, and complement.*

The full set of 12 figures is in `output/figures/`.

## Reproduce

```bash
git clone https://github.com/nabeegh-khan/ai-education-mixed-methods.git
cd ai-education-mixed-methods
conda create -n ai-edu-mm python=3.12 -y && conda activate ai-edu-mm
conda install pytorch cpuonly -c pytorch -y
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('vader_lexicon')"
```

Install PyTorch via conda with `cpuonly` before the pip packages; `pip install torch` on Windows causes DLL errors with BERTopic.

Download the two survey datasets manually and place them in `data/raw/`:
- Kaggle: [Students' Perceptions of AI in Education](https://www.kaggle.com/datasets/gianinamariapetrascu/survey-on-students-perceptions-of-ai-in-education) → `kaggle_survey.csv`
- Mendeley: [AI Adoption in Higher Education](https://data.mendeley.com/datasets/b89t4x2c2y/1) → `mendeley_survey.xlsx`

Then run notebooks 01 → 04 in order. Notebook 01's Reddit collection takes ~20 min; notebook 03's BERTopic embedding takes ~5 min on CPU.

```
ai-education-mixed-methods/
├── data/{raw, processed}
├── notebooks/   01 collection → 02 quantitative → 03 NLP → 04 integration
├── output/{figures, reports}
├── src/
└── README.md
```

## Limitations

- **Reddit isn't a random sample.** Posts were collected by search relevance, so the corpus skews toward high-engagement discussion; it's discourse, not a representative survey.
- **The surveys aren't representative either.** Mendeley is Indonesian universities, Kaggle is Romanian students, so generalizing beyond those populations is a stretch, and comparing them to a mostly-English Reddit corpus is apples-to-oranges in places.
- **VADER is a rough instrument here.** Compound scores saturate on long concatenated text, so the median is more trustworthy than the mean, and VADER is tuned for social media rather than the survey text.
- **The qualitative coding is automated, not human.** PhraseMatcher flags posts containing pre-defined phrases; it does not read them. That produces false positives on general AI terminology, no inter-rater reliability, and no ability to catch a theme expressed in language the dictionary does not contain. The code counts are approximate and should be read as a deductive keyword pass, not as hand coding.
- **One subscale is borderline.** The actual-use-pattern subscale reliability is α=0.672, so results involving it are read cautiously.

## References

- Creswell, Plano Clark. *Designing and Conducting Mixed Methods Research.* 2018.
- Grootendorst. "BERTopic: Neural topic modeling with a class-based TF-IDF procedure." 2022.
- Hutto, Gilbert. "VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text." 2014.

## Authorship and tooling

I designed the study, chose the datasets and the mixed-methods approach, ran the analyses, and interpreted and wrote up the results. I used Claude (Anthropic) as a coding assistant across the four notebooks; I reviewed, tested, and modified the code and verified the analyses against the data. The research decisions, analysis, and conclusions are my own.
