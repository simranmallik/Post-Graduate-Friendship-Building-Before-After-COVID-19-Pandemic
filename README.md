# Post-Graduate-Friendship-Building-Before-After-COVID-19-Pandemic
Analyzing shifts in post-graduate friendship discourse on YouTube before (2015–2019) and after (2021–2025) the COVID-19 pandemic. Uses zero-shot classification, emotion analysis, and TF-IDF logistic regression on YouTube comments to compare emotional framing and expressed challenges across periods.

# Shower Thoughts: Post-Graduate Friendship Discourse Before and After the Pandemic

**Team:** Simran Mallik, Ojas Sharma, Manav Patel

## Overview

This project analyzes how post-graduate friendship discourse on YouTube shifted between the pre-pandemic (2015–2019) and post-pandemic (2021–2025) periods. Using YouTube comment data, we examine changes in emotional framing and the frequency of expressed friendship challenges across the two periods.

We find that post-pandemic comments expressed significantly more sadness and neutral tone, less gratitude and optimism, and (counterintuitively) fewer explicit friendship challenges. Topic modeling helped clarify this: pre-pandemic discourse centered on the structural difficulty of making new friends, while post-pandemic discourse shifted toward grieving friendships already lost.

---

## Research Questions

1. How did the emotional tone of post-graduate friendship discourse change before vs. after the pandemic?
2. Did the frequency of comments expressing friendship challenges change across periods?

---

## Data Collection

- **Source:** YouTube Data API v3
- **Periods:** Pre-pandemic (Jan 2015 – Dec 2019) and post-pandemic (Jan 2021 – Dec 2025); 2020 excluded
- **Queries (5):** "making friends after college," "life after college friends," "lonely after graduation," "post grad loneliness," "why is it hard to make friends after college"
- **Pipeline:** 10,856 raw comments → 10,374 after period-window filtering → 4,332 balanced final comments (2,166 per period)

---

## Methodology

### Relevance Filtering
- Zero-shot classification using `cross-encoder/nli-deberta-v3-base`
- Candidate labels: *"post-college social life, loneliness, or friendship struggles"* vs. *"short reaction, filler, or off-topic comment"*
- Threshold: 0.45 → **1,716 relevant comments** retained (846 pre; 870 post)
- Validated via manual annotation of all 1,716 comments (initial filter): **67% accuracy**

### Task 1: Emotional Tone Analysis
- Model: `SamLowe/roberta-base-go_emotions` (RoBERTa fine-tuned on GoEmotions)
- Pre-processing: English-only, ≥80% ASCII characters, minimum 4 words → **1,465 comments**
- 7 emotions analyzed: excitement, sadness, optimism, disappointment, fear, gratitude, neutral
- Binarized at threshold 0.3; validated on 136-comment manually annotated holdout
- Statistical testing: chi-square + one-sided z-test per emotion

### Task 2: Challenge Classification
- Manual annotation of all 1,716 comments using a strict codebook (2 annotators per comment)
  - **True** if comment expressed: trouble making/maintaining friends, loneliness, barriers, or frustration/hopelessness
  - **740 challenging (43.1%)**, 976 not challenging (56.9%)
- Text cleaning: HTML entities, URLs, emojis, special characters removed → **1,672 comments**
- TF-IDF logistic regression classifier, 70/15/15 train/test/holdout split stratified by period
- Hypothesis testing: chi-square + one-sided z-test (H₁: p_post < p_pre) on combined 1,672 comments
- LDA topic modeling on challenging comments per period (3 topics, unigrams + bigrams)

---

## Key Results

### Emotional Tone
| Emotion | Pre-2020 | Post-2020 | Significant? |
|---|---|---|---|
| Sadness | 16.4% | 30.3% | ✓ (p < 0.001) |
| Neutral | 14.0% | 32.5% | ✓ (p < 0.001) |
| Gratitude | 16.9% | 9.3% | ✓ (p < 0.001) |
| Optimism | 7.6% | 3.4% | ✓ (p < 0.001) |
| Excitement | 2.9% | 1.0% | ✓ (p < 0.05) |
| Disappointment | ~8% | ~8% | ✗ |
| Fear | <1% | <1% | ✗ |

### Challenge Classification
- Classifier accuracy: **80%** (recall 0.85 for challenging comments)
- Pre-pandemic challenge rate: **57.8%** vs. post-pandemic: **32.7%**
- χ² = 105.08, p < 0.001; z = −10.30, p < 0.001
- Post-pandemic comments expressed **significantly fewer** friendship challenges

### Topic Modeling Interpretation
- **Pre-2020:** Themes of structural difficulty ("hard making," "making adult," "stay home," "lived closer"), active struggle with the process of building friendships
- **Post-2020:** Themes of grief and loss ("lost best," "losing best," "best years," "lost today"), processing the dissolution of existing friendships

<img src="topic_modeling.png" width="800"/>
