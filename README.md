
# Using Large Language Models to Analyze Engagement in Computational Thinking via Computational Physics Essays

This repository contains the analysis notebooks, de-identified human and LLM evaluation datasets, reasoning traces, rubric prompts, and instructional materials accompanying the manuscript:

> **Using Large Language Models to Analyze Engagement in Computational Thinking via Computational Physics Essays**  
> Sean Savage, Amir Bralin, Paul Hur, and N. Sanjay Rebello  
> *Physical Review Physics Education Research* (submitted)
> 
> Currently on arXiv: https://arxiv.org/abs/2605.07036

---

## Repository Structure

```text
├── CSV with Human and LLM/
│   ├── CPE_phrasing_ablation_results.csv   # 50-case stylistic robustness ablation scores & traces (Table VI)
│   ├── Human_coded_essays.csv              # Expert human ground-truth scores (N = 100)
│   ├── LLM_Ablation_Run1.csv               # Unconstrained prompt ablation — Run 1 (scores + reasoning traces)
│   ├── LLM_Ablation_Run2.csv               # Unconstrained prompt ablation — Run 2 (scores + reasoning traces)
│   ├── LLM_Ablation_Run3.csv               # Unconstrained prompt ablation — Run 3 (scores + reasoning traces)
│   ├── LLM_Main_Run1.csv                   # Primary constrained rubric — Run 1 (scores + reasoning traces)
│   ├── LLM_Main_Run2.csv                   # Primary constrained rubric — Run 2 (scores + reasoning traces)
│   └── LLM_Main_Run3.csv                   # Primary constrained rubric — Run 3 (scores + reasoning traces)
├── Python Files/
│   ├── Github_1_CSV_Prep_for_LLM.ipynb     # PII redaction & two-stage multimodal figure-to-text pipeline
│   ├── Github_2_LLM_Analysis.ipynb         # 3-run Chain-of-Thought LLM rubric evaluation (GPT-5.4-mini, T = 0.2)
│   ├── Github_3_LLM_HUMAN_Compared.ipynb   # Offline evaluation: Tables II–V, PABAK, Krippendorff's alpha, MAE, rater drift
│   └── Github_4_Phrasing_Ablation.ipynb    # Stylistic phrasing perturbation & robustness test (Table VI)
├── Supplemental_Material_A_CPE_Template.pdf  # Student-facing Jupyter Notebook assignment template
├── Supplemental_Material_B_Grading_Rubric.pdf  # Course pedagogical grading rubric
├── Supplemental_Material_C_LLM_Prompt.md       # Full constrained and unconstrained MEGA_SYSTEM_PROMPT text
├── requirements.txt
└── LICENSE
