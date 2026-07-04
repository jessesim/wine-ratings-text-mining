# Wine Ratings: What Factors Drive Quality? (Text Mining & NLP)

## Overview
This project utilizes data mining and Natural Language Processing (NLP) techniques to analyze over 130,000 wine reviews. The goal is to identify which factors—specifically price, region, variety, and linguistic patterns—most strongly contribute to higher wine ratings. 

*Note: This was a collaborative academic project. See the "My Contribution" section below for my specific role.*

## Tools & Libraries Used
* **Language:** R
* **Text Mining & NLP:** `tidytext` (Tokenization, TF-IDF, Stop-word removal)
* **Data Manipulation & Visualization:** `tidyverse`, `ggplot2`

## My Contribution
As the **Text Mining Analyst** for this team, my specific technical contributions included:
* **Text Processing:** Tokenized unstructured text descriptions and removed stop-words to prepare the data for NLP analysis.
* **TF-IDF Analysis:** Engineered Term Frequency-Inverse Document Frequency (TF-IDF) algorithms to identify vocabulary uniquely associated with specific wine quality tiers.
* **Frequency Ratio Analysis:** Calculated Elite-to-Standard word frequency ratios to isolate the most divisive and predictive descriptive terms.

## Dataset & Preprocessing
The dataset utilized was the Kaggle Wine Reviews dataset (~130,000 observations). To facilitate classification, wines were segmented into three quality tiers based on point distribution quartiles:
* **Standard:** $\le$ 86 points
* **Premium:** 87 - 90 points
* **Elite:** $\ge$ 91 points

## Text Mining Insights & Visualizations

### 1. The Distinct Vocabulary of Wine Quality (TF-IDF)
![TF-IDF Vocabulary](images/tf_idf_vocabulary.png)
* **Finding:** Elite wines are uniquely described using future-oriented aging potential (e.g., "2025", "2030") and highly complex, layered descriptors (e.g., "mace", "coiled", "moreish"). Standard wines are dominated by negative or generic descriptors (e.g., "watery", "diluted", "forced").

### 2. The Vocabulary of Quality (Frequency Ratios)
![Frequency Including Years](images/frequency_with_years.png)
![Frequency Excluding Years](images/frequency_excluding_years.png)
* **Finding:** Even after removing numeric years from the text mining algorithm, the vocabulary gap remains stark. Elite wines utilize high-complexity sensory terms ("impeccable", "dazzling"), while standard wines rely on simpler fruit/flavor terms. 
* **Impact:** Language sophistication strongly correlates with expert ratings. Vocabulary alone can serve as a powerful predictive indicator of a wine's quality tier.

## General EDA Findings
In addition to text mining, the team's exploratory data analysis revealed:
* **Price vs. Rating:** Higher-point wines tend to have higher prices, but price variance is extremely high (price alone is an imperfect predictor).
* **Geography & Variety:** Countries like France and Italy, and varieties like Pinot Noir and Cabernet Sauvignon, consistently cluster in higher rating tiers.

## Real-World Business Value
* **Producers & Marketers:** Can adjust labeling and marketing language to utilize elite-associated vocabulary to appeal to expert reviewers and consumers.
* **Retailers:** Can utilize text and numeric features to build recommendation systems (e.g., Vivino) or predict appropriate price tiers for new inventory.