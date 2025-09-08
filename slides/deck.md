---
marp: true
theme: default
paginate: true
---

<!-- Title slide -->

# Evaluation Tools & Metrics for Generative AI

## Hands‑on Workshop

This micro‑class introduces automatic and human evaluation for summarization and translation systems. You will compute common metrics, analyse their strengths and weaknesses, and perform your own human evaluations.

---

## Learning Objectives

- **Understand the role of evaluation** in generative AI and why it matters for research and deployment.
- **Compute and interpret** BLEU, ROUGE‑L, BERTScore and BLEURT on example data.
- **Appreciate human evaluation** and the MQM framework; build intuition for adequacy, fluency and consistency.
- **Combine metrics & human scores** to make more informed decisions.

---

## Session Agenda

1. **Theory overview** – metrics and concepts (10 min)
2. **Lab 1: Metrics Quickstart** – run notebook 01 and interpret results (20 min)
3. **Human evaluation** – use the Gradio app with MQM‑lite rubric (15 min)
4. **Lab 2: Compare Systems** – explore correlations in notebook 02 (20 min)
5. **Discussion & wrap‑up** – when metrics disagree; best practices (10 min)

---

## What Are Evaluation Metrics?

An **evaluation metric** is a function that assigns a number to quantify the quality of a generated text compared with one or more references.  Metrics allow rapid comparison of systems but can introduce bias.  Many early metrics rely on *n‑gram* overlap, while newer ones use embeddings or learned models.  

Metrics are useful proxies but **should not be treated as absolute truths**. Always consider multiple metrics and include human judgement.

---

## N‑gram‑Based Metrics

- **BLEU** measures how many *n*-grams in the candidate appear in the reference; it is precision‑oriented and includes a brevity penalty.
- **ROUGE‑L** computes the longest common subsequence between candidate and reference, focusing on recall.

**Strengths:** simple, fast, reproducible.  
**Limitations:** insensitive to synonyms and paraphrases; penalises rephrasing and different order.

---

## Embedding‑Based Metrics

- **BERTScore** leverages contextual embeddings from BERT to compute precision and recall via cosine similarity.
- It better reflects semantic similarity and handles paraphrases and word order variations.

**Strengths:** captures meaning beyond exact matches.  
**Limitations:** slower to compute; depends on the pre‑trained model and may inherit its biases.

---

## Learned Metrics

- **BLEURT** fine‑tunes a BERT‑based model on millions of synthetic and a few thousand human‑rated examples.
- It achieves state‑of‑the‑art correlation with human judgements and adapts to distribution shifts.

**Strengths:** high correlation with human ratings; robust to paraphrasing and noise.  
**Limitations:** requires fine‑tuning and may be biased to training data; less interpretable.

---

## MQM & Human Evaluation

**MQM (Multidimensional Quality Metrics)** is a framework for analytic translation quality evaluation.  It uses a standardized error typology to identify quality issues and reduces subjectivity.  In this workshop we employ a simplified **MQM‑lite** rubric with three dimensions:

| Dimension | Description |
|-----------|------------|
| **Adequacy** | How much of the source information is preserved? |
| **Fluency** | Is the text grammatical and natural? |
| **Consistency** | Is terminology used consistently and the output internally coherent? |

Human evaluation complements automatic metrics, especially when metrics disagree.

---

## Metric Families Visualised

![Metrics Diagram](../assets/figures/metrics_diagram.png)

This conceptual illustration shows three families of metrics:

1. **N‑gram metrics** count overlapping tokens.
2. **Embedding metrics** compare contextual vectors.
3. **Learned metrics** use neural networks trained on human judgements.

---

## Do → See → Think: Quickstart

**Do:** Open notebook **`01_metrics_quickstart.ipynb`** and run all cells.  It calculates BLEU, ROUGE‑L, BERTScore and BLEURT on a small set of summaries and exports `results.csv`.

**See:** Examine the results table and note how scores differ across metrics.  Which metric shows the highest variation? Which are most similar?  

**Think:** Why might BLEU and ROUGE disagree with BERTScore or BLEURT on certain examples?  Reflect on the strengths and weaknesses discussed earlier.

---

## Do → See → Think: Compare Systems

**Do:** Run **`02_compare_systems.ipynb`**.  Two systems (baseline vs. improved) are compared on the same dataset using all metrics.  If you have collected human scores with the Gradio app, place `human_eval.csv` in the `app/` folder before running.

**See:** Observe the correlation plot between metric scores and human ratings.  Does any metric align better with human evaluation?  Are there cases where metrics rank systems differently?

**Think:** When metrics disagree, which one do you trust more and why?  Could combining metrics provide a more reliable indicator?

---

## Quiz 1

Which metric relies on contextual embeddings rather than exact *n*-gram matches?

- A) **BLEU**
- B) **ROUGE‑L**
- C) **BERTScore**
- D) **None of the above**

*Answer:* C. BERTScore uses BERT embeddings to compare sentences.

---

## Quiz 2

Which of the following statements about **BLEURT** is true?

- A) It counts overlapping *n*-grams between candidate and reference.
 - B) It is a learned metric fine‑tuned on synthetic and human‑rated data.
- C) It does not require any training data.
- D) It only works for machine translation and not summarization.

*Answer:* B. BLEURT is trained on synthetic and human evaluation data to model human judgments.

---

## Quiz 3

Why is it important to combine automatic metrics with human evaluation?

- A) Metrics capture all aspects of quality and human evaluation is unnecessary.
- B) Human evaluation reduces subjectivity and bias.
 - C) Metrics can be biased and may disagree; human ratings provide a more reliable ground truth.
- D) Combining them increases computational cost without any benefit.

*Answer:* C. Human evaluation complements metrics because it captures nuance and can reveal when metrics fail.

---

## Conclusion & Next Steps

In this workshop you learned about **BLEU**, **ROUGE‑L**, **BERTScore**, **BLEURT** and **MQM‑lite**.  No single metric is perfect; combining multiple metrics and incorporating human judgement yields the best assessment of generative systems.

Next, explore your own datasets and models using the provided notebooks and application.  For further reading, consult the references on the next slide.

---

## Sources

* **BLEU:** Papineni et al., 2002 – [ACL Anthology](https://aclanthology.org/P02-1040.pdf)  
* **ROUGE:** Lin, 2004 – [Microsoft Research](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/was2004.pdf)  
* **BERTScore:** Zhang et al., 2019 – [arXiv](https://arxiv.org/pdf/1904.09675.pdf)  
* **BLEURT:** Sellam et al., 2020 – [ACL Anthology](https://aclanthology.org/2020.acl-main.704.pdf)  
* **MQM:** Overview from [TheMQM.org](https://themqm.org/)  
* **WMT Metrics Shared Task** – [WMT Metrics Task](https://wmt-metrics-task.github.io/)

---