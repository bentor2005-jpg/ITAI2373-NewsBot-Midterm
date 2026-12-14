# NewsBot Intelligence System

## Student Information

- **Student:** Benjamin Torres
- **Course:** ITAI 2373 – Natural Language Processing
- **Project:** Midterm NewsBot Intelligence System
- **Project Type:** Individual Project

## Project Overview

The NewsBot Intelligence System is an automated news analysis application that uses Natural Language Processing and machine learning to transform unstructured news articles into meaningful information.

The system automatically classifies articles, analyzes sentiment, extracts named entities, identifies grammatical patterns, and generates business insights.

## Project Objectives

- Preprocess and normalize unstructured news articles.
- Extract meaningful text features using TF-IDF.
- Analyze grammatical and syntactic patterns.
- Identify positive, negative, and neutral sentiment.
- Train and evaluate multiple classification algorithms.
- Extract named entities and identify co-occurrence relationships.
- Integrate multiple NLP techniques into a complete news intelligence system.

## Dataset

The project uses the BBC News Classification dataset available through Kaggle.

**Dataset source:** https://www.kaggle.com/competitions/learn-ai-bbc/data

The prepared dataset contains 1,440 articles across five categories:

| Category | Articles |
|---|---:|
| Sports | 342 |
| Business | 335 |
| Politics | 266 |
| Entertainment | 263 |
| Technology | 234 |
| **Total** | **1,440** |

## NLP Modules

### Module 1 – Introduction and Business Context

Explores business applications of automated news analysis, including media monitoring, market research, and business intelligence.

### Module 2 – Text Preprocessing

Implements text cleaning, tokenization, normalization, stopword removal, and lemmatization.

- Average words before preprocessing: 385.22
- Average words after preprocessing: 209.69
- Word count reduction: 45.57%

### Module 3 – Text Representation

Uses TF-IDF to transform text into numerical features.

- Feature matrix: 1,440 × 5,000
- Vocabulary size: 5,000
- Matrix sparsity: 97.44%

### Module 4 – Part-of-Speech Tagging

Identifies grammatical patterns using NLTK.

- 43 different POS tags identified.
- Compared nouns, verbs, adjectives, adverbs, and numerical expressions across news categories.

### Module 5 – Syntax Parsing and Semantic Analysis

Uses spaCy dependency parsing to extract sentence structures, noun phrases, verb phrases, subjects, objects, and action relationships.

- 25 articles analyzed.
- Eight numerical syntactic features extracted.

### Module 6 – Sentiment and Emotion Analysis

Uses VADER to analyze article-level sentiment.

| Sentiment | Articles | Percentage |
|---|---:|---:|
| Positive | 1,013 | 70.35% |
| Negative | 416 | 28.89% |
| Neutral | 11 | 0.76% |

Entertainment had the highest average sentiment score, while Politics had the lowest.

### Module 7 – Multi-Class Text Classification

Multiple machine learning algorithms were trained and evaluated using an 80/20 training and testing split.

| Model | Test Accuracy | CV Accuracy |
|---|---:|---:|
| Naive Bayes | 93.75% | 95.49% |
| Logistic Regression | 94.10% | 94.53% |
| SVM | 94.79% | 94.88% |
| Tuned Logistic Regression | 95.49% | 96.01% |
| TF-IDF Only Logistic Regression | 95.14% | 96.27% |

The final selected model was TF-IDF-only Logistic Regression because it achieved the highest cross-validation accuracy.

### Module 8 – Named Entity Recognition

Uses spaCy to identify named entities, including people, organizations, locations, dates, and monetary values.

- Total entity mentions: 40,576
- Entity types: 18
- Average entities per article: 28.18

Additional analysis included entity frequency, entity co-occurrence networks, and article sentiment associations.

## System Architecture

News Article Input → Text Preprocessing → TF-IDF Representation → Classification → Sentiment Analysis → POS Tagging → Syntax Parsing → Named Entity Recognition → Business Insights

## System Testing

The integrated system successfully processed six demonstration articles.

| Test Article | Predicted Category | Confidence |
|---|---|---:|
| Microsoft AI Acquisition | Technology | 34.87% |
| Lakers Championship | Sports | 60.07% |
| Climate Change Report | Politics | 26.33% |
| Bank Quarterly Profits | Business | 93.85% |
| International Film Awards | Entertainment | 92.48% |
| Government Election Plans | Politics | 86.70% |

The three additional articles with predefined expected categories were classified correctly.

The climate change article demonstrated the limitations of classification when an article falls outside the available categories.

## Comprehensive Dashboard

![NewsBot Comprehensive Dashboard](newsbot_dashboard.png)

The dashboard presents dataset distribution, preprocessing results, classification performance, sentiment patterns, grammatical patterns, and named entity distributions.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- spaCy
- Scikit-learn
- Matplotlib
- Seaborn
- WordCloud
- Plotly
- NetworkX
- VADER Sentiment Analyzer

## How to Run the Project

1. Download the Jupyter notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Download the BBC News Training dataset from Kaggle.
5. Upload BBC News Train.csv to the Colab session.
6. Run the notebook cells in order.
7. Review the generated visualizations and analysis.
8. Test the NewsBot system using new article titles and content.

## Business Applications

- Automated news categorization
- Media monitoring
- Market intelligence
- Brand reputation monitoring
- Content recommendation
- Research assistance
- Information extraction

## Limitations

- The system supports only five news categories.
- The dataset does not provide separate titles or publication dates.
- Sentiment analysis may misinterpret sarcasm and context.
- Named entity recognition may produce incorrect classifications.
- Syntactic analysis was performed on a limited sample.
- Entity co-occurrence does not establish direct relationships.
- Classification confidence may decrease for unfamiliar articles.
- The dataset may not represent current news coverage.

## Future Improvements

- Implement transformer-based language models.
- Expand the available news categories.
- Integrate real-time news APIs.
- Improve entity normalization.
- Develop a web-based user interface.
- Improve sentiment analysis and confidence calibration.
- Evaluate the system using newer and more diverse news sources.

## Individual Contribution and AI Assistance

This project was completed individually using the provided starter notebook. I worked through the implementation, executed the code, reviewed the generated results, and documented the findings.

ChatGPT was used to assist with code implementation, debugging, explanations, analysis, and documentation.

## References

- BBC News Classification Dataset – https://www.kaggle.com/competitions/learn-ai-bbc/data
- NLTK Documentation – https://www.nltk.org/
- spaCy Documentation – https://spacy.io/
- Scikit-learn Documentation – https://scikit-learn.org/
- Pandas Documentation – https://pandas.pydata.org/

## Conclusion

The NewsBot Intelligence System demonstrates how multiple NLP techniques can be integrated into an automated application that extracts useful information from unstructured news articles. The project achieved strong classification performance while identifying opportunities for future improvements.
