# LLM Model Output and Word Count Analysis
## Project Visualization

![LLM Model Comparison Chart](model-comparison-chart.png..png)
## Project Overview

This project analyses word-count accuracy across five AI language models using Microsoft Excel. The objective was to evaluate how closely each model's generated word count matched its assigned target.

The analysis focuses on average word-count difference and Mean Absolute Error (MAE).

## Dataset

- **Dataset:** LLM Extra API Passages
- **Records analysed:** 4,998
- **Models compared:** 5
- **Missing values:** 0
- **Duplicate IDs:** 0

## Tools and Techniques

**Tool:** Microsoft Excel

Techniques used:
- Data cleaning and validation
- Excel Tables
- COUNTIF and AVERAGE functions
- ABS function
- Calculated columns
- PivotTables
- Data visualization
- Analytical reporting

## Data Analysis

Three calculated columns were created:

1. `id_count` – checked the frequency of each ID.
2. `word_difference` – calculated actual word count minus target word count.
3. `absolute_error` – calculated the absolute difference between actual and target word counts.

### Evaluation Metrics

- **Average Word Difference:** Measures whether a model tends to produce more or fewer words than its target.
- **Mean Absolute Error (MAE):** Measures the average size of the deviation from the target, regardless of direction.

## Key Findings

| Model | Average Word Difference | Average Absolute Error |
|---|---:|---:|
| claude-fable-5 | 0.88 | 2.20 |
| claude-opus-4-6 | 6.81 | 7.26 |
| claude-opus-4-8 | 2.53 | 3.29 |
| claude-opus-5 | 3.59 | 4.01 |
| claude-sonnet-5 | 9.12 | 9.34 |

### Overall Results

- Overall average word difference: **+4.59 words**
- Overall Mean Absolute Error: **5.22 words**
- Exact word-count matches: **479**
- Exact match rate: **9.58%**

## Conclusion

Among the five models analysed, claude-fable-5 achieved the lowest Mean Absolute Error of approximately 2.20 words, demonstrating the closest word-count alignment with its target.

Claude-sonnet-5 recorded the highest Mean Absolute Error of approximately 9.34 words.

The findings indicate that the models generally produced more words than their assigned targets.

**Important limitation:** This project evaluates word-count accuracy only. It does not establish overall AI response quality, factual accuracy, relevance, or reasoning ability.

## Skills Demonstrated

- Microsoft Excel
- Data cleaning and validation
- Statistical analysis
- PivotTable reporting
- Data visualization
- Analytical interpretation
- Technical documentation
