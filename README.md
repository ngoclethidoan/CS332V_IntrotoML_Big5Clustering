# How Many Personality Types Are There? A Clustering Study of Big Five Data

Final project for **Introduction to Machine Learning (CS332V)**, Tan Tao University, Fall 2026.

We cluster the Big Five personality profiles of ~592,000 people with **K-Means** and **Mean-Shift** to ask whether distinct "personality types" exist.

**Short answer:** not really. The data forms one continuous mass with a single dense core. K-Means with K = 4 gives four stable, interpretable *tendencies*, but the boundaries between them are blurred.

---

## Research questions

1. When people are clustered on their five trait scores, how many groups appear, and what characterizes each group?
2. Are those groups stable and interpretable?

## Data

- **Source:** Open-Source Psychometrics Project, online test collected 2016–2018, via [Kaggle (tunguz/big-five-personality-test)](https://www.kaggle.com/datasets/tunguz/big-five-personality-test)
- **Size:** 1,015,341 records; 50 IPIP items (10 per trait) rated 1–5
- The dataset is **not included** in this repository. The notebook downloads it automatically with `kagglehub`.

| Code | Trait | High score means |
|---|---|---|
| EXT | Extraversion | sociable, energetic |
| EST | Neuroticism | anxious, easily stressed |
| AGR | Agreeableness | empathetic, cooperative |
| CSN | Conscientiousness | organized, plans ahead |
| OPN | Openness | imaginative, enjoys new ideas |

## Pipeline

1. **Cleaning:** keep IPC = 1, drop missing and zero answers, keep completion time 100–3600 s, leaving **592,497 people**
2. **Scoring:** reverse-key items using the IPIP scoring key (new = 6 − old), verified by item-rest correlations; trait score = mean of 10 items
3. **EDA:** single-peaked distributions, weak correlations between traits (|r| ≤ 0.31), US-heavy sample (49.8%)
4. **Preprocessing:** StandardScaler
5. **Modeling:**
   - Baseline: everyone in one group
   - **K-Means**, K = 2–10, on the full data (Elbow + Silhouette)
   - **Mean-Shift**, bandwidth 1.14–2.50, on a 10,000-person sample
6. **Evaluation:** Silhouette, cluster sizes, stability (5 seeds + two random halves, ARI), interpretability, error analysis with per-point Silhouette

## Key results

| (same 10,000-person sample) | K-Means (K = 4) | Mean-Shift (bandwidth 1.61) |
|---|---|---|
| Silhouette | 0.167 | 0.184 |
| Largest cluster | 30.6% | 97.9% |
| Stability | ARI 0.978–0.997 across seeds; 0.95 between halves | small clusters change with the sample |

**Four K-Means tendencies**

| Cluster | Share | Standout traits |
|---|---|---|
| Independent and rational | 18.2% | very low Agreeableness |
| Sensitive and spontaneous | 26.3% | high Neuroticism, low Conscientiousness |
| Reserved and practical | 24.8% | very low Openness |
| Energetic and steady | 30.6% | calmest; above-average Extraversion, Conscientiousness, Agreeableness |

![Cluster profiles](figures/cluster_profiles.png)

**Takeaways**
- Mean-Shift finds one dense core holding ~98% of people, so there are no clearly separated types.
- K-Means splits that core into four stable but overlapping tendencies; about one fifth of people sit near a cluster boundary.
- Mean-Shift's higher Silhouette comes from a few small outlier groups. **A higher metric does not mean a more useful grouping.**

## Limitations

- Self-reported, self-selected, US-heavy online sample
- No natural cluster structure, so choosing K = 4 involves judgment
- Mean-Shift only run on 10,000 rows
- Averaging items loses facet-level detail; no external validation

## How to run

Open `FinalProject.ipynb` in Google Colab and run all cells. The data is downloaded automatically. Tested with Python 3.13, scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6.

## Repository structure

```
├── README.md
├── FinalProject.ipynb   # full analysis
├── report.pdf           # written report
├── slides.pdf           # presentation slides
└── figures/             # figures used in this README
```

## Team

- Dang Tan Thanh (2402055): data cleaning, scaling, K-Means, stability analysis, cluster profiles
- Le Thi Doan Ngoc (2402026): trait scoring, EDA, Mean-Shift, model comparison, error analysis, limitations

Instructor: Dr. Tran Duy Hien

## AI usage

[Copy the exact AI declaration from the submitted report here.]

## References

- Goldberg, L. R. (1992). The development of markers for the Big-Five factor structure. *Psychological Assessment*, 4(1), 26–42.
- IPIP scoring key: https://ipip.ori.org/newBigFive5broadKey.htm
- James, G., et al. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer.