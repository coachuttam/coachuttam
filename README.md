![banner](https://raw.githubusercontent.com/coachuttam/coachuttam/main/Git.jpeg)

## Uttam Kumar

AI Engineer building explainable AI for banking and financial crime. I fine-tune small language
models, combine them with classical machine learning and graph neural networks, and design the
system so an analyst can check every claim against its evidence before anything is approved.
Bengaluru, India.

**[Resume (PDF)](Uttam_Kumar_AI_Engineer_Resume.pdf)** · [LinkedIn](https://www.linkedin.com/in/uttamkumar-datascientist) · [Hugging Face](https://huggingface.co/coachuttam) · uttamott@gmail.com

---

### Flagship: Explainable AML Triage Pipeline

**[aml-pipeline](https://github.com/coachuttam/aml-pipeline)**: an end-to-end anti-money-laundering
alert workflow that brings my four AML projects together:

```
LightGBM risk score + SHAP reasons → evidence from the transaction graph
→ fine-tuned Qwen2.5-7B case note → automated fact check → GNN second opinion
→ analyst approval → goAML-style STR draft → append-only audit log
```

- Qwen2.5-7B fine-tuned with QLoRA, distilled from a gpt-4.1-mini teacher, then quantised to a
  4.7 GB GGUF that runs **fully offline** with Ollama, so case data stays on the machine.
- Evaluated **once** on 200 held-out IBM AMLworld alerts against a prompted gpt-4.1-mini baseline:
  typology correct 18/37 vs 12/37 (small sample; confidence intervals overlap), "unclear" on
  136/147 false alarms vs 0/147, and 0.9 vs 2.7 invented facts per 1,000 checked claims.
- Every transaction ID, account, amount and date in a note is verified against its source evidence.
  242 automated tests.

---

### The AML projects behind it

**[AML IBM benchmark](https://github.com/coachuttam/aml-ibm-experiment)**: machine learning vs rules
LightGBM against five transaction-monitoring rules on IBM's public 5-million-transaction dataset.
Matches the rules' recall with **715 alerts instead of 167,778**. Time-split and leakage-tested. 229 tests.
[Plain-English explainer](https://github.com/coachuttam/aml-ibm-experiment/blob/main/docs/EXPLAINED.md)

**[GNN transfer learning](https://github.com/coachuttam/aml-gnn-transfer)**: AML with few labels
Graph neural networks pre-trained on one IBM AMLworld bank dataset and fine-tuned on another.
With only 10% of labels, F1 rose from 0.171 to 0.298 and precision@100 from 0.44 to 0.92.

**[AML Alert Investigator](https://github.com/coachuttam/aml-alert-investigator)**: small model, strict guardrails
Qwen2.5-1.5B fine-tuned with QLoRA to draft alert investigations as strict JSON. Python computes
every number, each claim links to its transactions, and an analyst approves or overrides.
Scored against tuned rules on a held-out set, including where the rules won. 143 tests.
[Live demo](https://aml-alert-investigator.streamlit.app) ·
[Model](https://huggingface.co/coachuttam/aml-alert-investigator-qwen2.5-1.5b-qlora)

---

### Other work

- **[credit-intel](https://github.com/coachuttam/credit-intel)**: draft credit memos from
  annual-report PDFs; a human verifies every draft.
- **[market-research-agent](https://github.com/coachuttam/market-research-agent)**: researches a
  company from live web sources and produces a Word report with charts.
- **[Brain tumour segmentation](https://github.com/coachuttam/Brain-Tumor-detection)**: MSc thesis,
  U-Net on BraTS distilled into a smaller model for faster inference.

---

### Background

- MSc Data Science, Liverpool John Moores University
- MSc Sports Science, University of Limerick; peer-reviewed publication in the International Journal of Sports Medicine
- Nine years in the Indian Army Medical Corps

<sub>The AML repositories are public for viewing and evaluation only; all rights reserved.</sub>
