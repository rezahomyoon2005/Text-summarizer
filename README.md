````markdown
# Hybrid Text Summarization Project
### Extractive + Abstractive + Evaluation

**Author:** Reza Homayoun  
**Date:** 2026/2/19  

---

## 1. Introduction

This project implements and compares three text summarization approaches:

- **Extractive (TextRank-based)**: Extracts key sentences from the original text.
- **Abstractive (T5 Transformer)**: Generates summaries by rewriting and paraphrasing.
- **Hybrid (Extractive + Abstractive refinement)**: Combines both methods for improved readability and informativeness.

The models are evaluated using **ROUGE** and **BARTScore** metrics.

---

## 2. Project Workflow

1. **Import Libraries**: NLTK, Sklearn, NetworkX, Transformers, Rouge, Torch, Pandas, NumPy.
2. **Preprocessing**: Sentence tokenization, cleaning, and TF-IDF vectorization.
3. **Extractive Summarization**: TextRank-based algorithm for key sentence extraction.
4. **Abstractive Summarization**: Transformer model (T5/BART) for generating natural summaries.
5. **Hybrid Summarization**: Refinement of Extractive summaries using the Abstractive model.
6. **Evaluation**: ROUGE and BARTScore metrics computation.
7. **Conclusion**: Analysis and comparison of results.

---

## 3. Example Input Text

```text
Climate change has become one of the most pressing global challenges of our time. 
Rising temperatures, melting glaciers, and extreme weather events are clear signs that the Earth's climate is changing rapidly. 
Scientists warn that human activities, especially the burning of fossil fuels and deforestation, are the primary drivers of this crisis. 
Governments around the world are attempting to reduce carbon emissions through international agreements and renewable energy initiatives. 
However, progress has been uneven, and many experts believe that stronger policies and global cooperation are urgently needed. 
At the same time, technological innovations such as electric vehicles and clean energy solutions offer hope for a more sustainable future.
````

---

## 4. Evaluation of Summarization Models Using ROUGE

ROUGE (Recall-Oriented Understudy for Gisting Evaluation) measures **n-gram overlap** between the generated summary and the reference summary.

* **ROUGE-1**: Unigram overlap
* **ROUGE-2**: Bigram overlap
* **ROUGE-L**: Longest Common Subsequence (LCS)

> ROUGE captures content similarity rather than exact sentence structure, making it suitable for both short and long summaries.

### ROUGE Results

| Method      | ROUGE-1 F1 | ROUGE-2 F1 | ROUGE-L F1 |
| ----------- | ---------- | ---------- | ---------- |
| Extractive  | 0.429      | 0.208      | 0.388      |
| Abstractive | 0.376      | 0.193      | 0.353      |
| Hybrid      | 0.424      | 0.193      | 0.353      |

---

## 5. BARTScore Explanation

BARTScore evaluates the quality of a summary using a **pre-trained sequence-to-sequence model (BART)** by computing the log-probability of the summary given the source text.

* Higher (less negative) scores indicate better alignment between summary and source.
* Captures both factual consistency and fluency.
* Useful as a complementary metric to ROUGE for abstractive summarization.

### BARTScore Results

| Method      | BARTScore |
| ----------- | --------- |
| Extractive  | -2.781    |
| Abstractive | -2.843    |
| Hybrid      | -2.847    |

---

## 6. Conclusion

This project implemented and compared three approaches to text summarization:

1. **Extractive (TextRank)** – Performs best in preserving key information, achieving the highest ROUGE and BART scores.
2. **Abstractive (BART / T5)** – Generates more natural and fluent summaries, but slightly loses some detailed information.
3. **Hybrid** – Combines Extractive and Abstractive, offering a balance between informativeness and readability, though ROUGE-2 slightly decreases.

### Key Insights

* Extractive methods are reliable for factual accuracy and coverage.
* Abstractive methods improve readability and coherence.
* Hybrid approach balances fidelity and fluency.
* Quantitative evaluation using **ROUGE** and **BARTScore** provides clear evidence of strengths and weaknesses of each method.

---





