# genai‑eval‑workshop

This repository contains a hands‑on workshop on **evaluation tools and metrics for generative AI**.  Participants will learn about common automatic metrics such as **BLEU**, **ROUGE‑L**, **BERTScore** and **BLEURT**, explore the **MQM‑lite** rubric for human evaluation and use Jupyter notebooks and a Gradio app to experiment with both automatic and human scoring.

## Repository Structure

```
/notebooks/
  01_metrics_quickstart.ipynb    # compute BLEU, ROUGE‑L, BERTScore, BLEURT on sample data
  02_compare_systems.ipynb       # compare baseline vs. improved system and explore correlations
/app/
  app.py                         # Gradio app for MQM‑lite human evaluation
  rubric.yaml                    # definition of MQM‑lite dimensions and weights
  sample_data.jsonl              # small set of source/reference pairs for evaluation
/slides/
  deck.md                        # Marp‑formatted slide deck (convert to PDF via Marp CLI)
/assets/
  figures/                       # charts and diagrams exported from notebooks and the slides
/docs/
  instructor_guide.md            # instructor guide (Spanish) with glossary and tips
  reading_list.md                # references and links to core papers
requirements.txt                 # Python dependencies
LICENSE                          # MIT License
.gitignore                       # ignored files
```

## Getting Started

1. **Install Python dependencies** (Python 3.10+ is recommended).  Create and activate a virtual environment, then run:

```bash
pip install -r requirements.txt
```

The first run will download models for **BLEURT**; this may take a few minutes.

2. **Launch the notebooks**.  Start Jupyter:

```bash
jupyter notebook
```

Navigate to the `notebooks/` folder and open `01_metrics_quickstart.ipynb`.  Run all cells to compute metrics on a small summarization subset and save `results.csv` in `assets/figures/`.  Then open `02_compare_systems.ipynb` to compare two systems and visualize correlations with human evaluation.

3. **Run the human evaluation app**.  From the repository root:

```bash
python app/app.py
```

The Gradio interface will open in your browser (typically at `http://127.0.0.1:7860`).  For each example, read the source and reference, then rate **Adequacy**, **Fluency** and **Consistency** on a 0–5 scale.  Click *Save and Next* to proceed.  You can download your annotations as `human_eval.csv`, which is used by the second notebook to compute correlations.

4. **Slides**.  The presentation for this workshop is provided in `slides/deck.md` (Marp format).  To view the slides, install [Marp CLI](https://github.com/marp-team/marp-cli) or use the Marp VS Code extension.  For example:

```bash
npx @marp-team/marp-cli slides/deck.md -o slides/deck.pdf
```

If you prefer to import into **Canva**, upload `deck.md` or the exported PDF and adjust the design.  A placeholder QR code can be added pointing to the Gradio app URL once deployed.

## Learning Objectives

- Explain why evaluation is critical for generative AI models.
- Compute and interpret several automatic metrics (BLEU, ROUGE‑L, BERTScore, BLEURT).
- Understand the strengths and limitations of *n*-gram, embedding‑based and learned metrics.
 - Use the MQM‑lite rubric to perform human evaluation and appreciate subjectivity and context.
 - Combine multiple automatic metrics and human evaluation for a robust assessment.

## Runbook by Duration

The workshop can be adapted to different time slots.  Below is a suggested outline for 45, 60 and 90 minutes.  Each block alternates slides and hands‑on activities.

| Duration | Hook | Theory | Lab 1 (Metrics) | Human Eval | Lab 2 (Compare) | Debrief |
|---------:|----:|------:|---------------:|-----------:|----------------:|--------:|
| **45 min** | 5 min | 8 min | 15 min | 12 min | – | 5 min |
| **60 min** | 5 | 10 | 20 | 15 | – | 10 |
| **90 min** | 5 | 12 | 25 | 25 | 15 | 8 |

For the 90‑minute session, the extra time can be used for a document‑level demonstration or in‑depth discussion.

## Assessment

Automatic metrics provide fast and reproducible scores but have limitations.  For example, BLEU and ROUGE rely on surface *n*-gram overlap and may penalize paraphrases; see Papineni et al. (2002) and Lin (2004) for details on these metrics.  In contrast, BERTScore and BLEURT use contextual embeddings and learned models (Zhang et al., 2019; Sellam et al., 2020).  No single metric captures all aspects of quality; **metric absolutism** should be avoided.

To assess a system comprehensively:

1. **Compute multiple metrics** on your outputs using the provided notebooks.
2. **Collect human annotations** with the Gradio app using the MQM‑lite rubric (Adequacy, Fluency, Consistency).  Export to `human_eval.csv`.
3. **Analyse correlations** between metrics and human scores in `02_compare_systems.ipynb`.  Look for disagreements and investigate the underlying examples.
4. **Discuss findings** with peers.  When metrics disagree, rely on human judgment to understand the source of disagreement and adjust your evaluation strategy.

## Sources

The core papers and resources used in this workshop are listed below and are also referenced in the slides and notebooks.

* **BLEU** – Papineni et al., 2002: proposes the bilingual evaluation understudy metric, a quick and inexpensive automatic evaluation for machine translation ([ACL Anthology](https://aclanthology.org/P02-1040.pdf)).
* **ROUGE** – Lin, 2004: introduces a recall‑oriented metric for automatic evaluation of summaries ([Microsoft Research](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/was2004.pdf)).
* **BERTScore** – Zhang et al., 2019: evaluates text generation using contextual embeddings from BERT ([arXiv](https://arxiv.org/pdf/1904.09675.pdf)).
* **BLEURT** – Sellam et al., 2020: a learned metric based on BERT trained on synthetic and human‑rated examples ([ACL Anthology](https://aclanthology.org/2020.acl-main.704.pdf)).
* **MQM** – The official MQM website provides an overview of multidimensional quality metrics for translation ([themqm.org](https://themqm.org/)).
* **WMT Metrics Shared Task** – describes how metrics are evaluated against human judgments at system and segment levels ([WMT Metrics Task](https://wmt-metrics-task.github.io/)).

For additional readings, consult `docs/reading_list.md`.

---

If you encounter any issues or have suggestions for improving this workshop, please open an issue or submit a pull request.