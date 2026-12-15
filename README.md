# Using Large Language Models to Analyze Engagement in Computational Thinking via Computational Physics Essays

This repository contains the analysis notebooks, de-identified human and LLM evaluation datasets, Chain-of-Thought reasoning traces, rubric prompts, and instructional materials accompanying the manuscript:

> **Using Large Language Models to Analyze Engagement in Computational Thinking via Computational Physics Essays**  
> Sean Savage, Amir Bralin, Paul Hur, and N. Sanjay Rebello  
> *Physical Review Physics Education Research* (submitted)  
> Currently on arXiv: https://arxiv.org/abs/2605.07036

---

## Repository Structure

Files are organized below in the sequential order of the four-stage analysis pipeline:

```text
├── Python Files/
│   ├── Github_1_CSV_Prep_for_LLM.ipynb         # 1. PII redaction & two-stage multimodal figure-to-text pipeline
│   ├── Github_2_LLM_Analysis.ipynb             # 2. 3-run Chain-of-Thought LLM rubric scoring (GPT-5.4-mini, T = 0.2)
│   ├── Github_3_LLM_HUMAN_Compared.ipynb       # 3. Offline evaluation: Tables II–V, PABAK, Krippendorff's α, MAE, rater drift
│   └── Github_4_Phrasing_Ablation.ipynb        # 4. Stylistic phrasing perturbation & robustness test (Table VI)
├── CSV with Human and LLM/
│   ├── Human_coded_essays.csv                  # Expert human ground-truth scores (N = 100)
│   ├── LLM_Main_Run1.csv                       # Primary constrained rubric — Run 1 (scores + reasoning traces)
│   ├── LLM_Main_Run2.csv                       # Primary constrained rubric — Run 2 (scores + reasoning traces)
│   ├── LLM_Main_Run3.csv                       # Primary constrained rubric — Run 3 (scores + reasoning traces)
│   ├── LLM_Ablation_Run1.csv                   # Unconstrained prompt ablation — Run 1 (scores + reasoning traces)
│   ├── LLM_Ablation_Run2.csv                   # Unconstrained prompt ablation — Run 2 (scores + reasoning traces)
│   ├── LLM_Ablation_Run3.csv                   # Unconstrained prompt ablation — Run 3 (scores + reasoning traces)
│   └── CPE_phrasing_ablation_results.csv       # 50-case stylistic phrasing ablation scores & traces (Table VI)
├── Supplemental_Material_A_CPE_Template.pdf    # Student-facing Jupyter Notebook assignment template
├── Supplemental_Material_B_Grading_Rubric.pdf   # Course pedagogical grading rubric
├── Supplemental_Material_C_LLM_Prompt.md        # Full constrained and unconstrained MEGA_SYSTEM_PROMPT text
├── requirements.txt
└── LICENSE
```

---


## Data Availability & IRB Privacy Boundary

Data collection and secondary analysis were approved under **Purdue University IRB Protocol `IRB-2020-1007`**. In accordance with student privacy protections and de-identified data-sharing standards in Physics Education Research:

* **Withheld:** Raw student Jupyter notebooks (`.ipynb`) and full cleaned notebook text transcripts (`CPE_Cleaned`) are not publicly shared.
* **Included:** De-identified notebook IDs, item-level binary scores (20 sub-practices), holistic quality scores (0–2 scale), complete LLM-generated Chain-of-Thought reasoning traces across all runs, full rubric prompts, and student assignment templates are provided in full.

---

## Setup

1. **Clone the repository and install dependencies:**
   ```bash
   git clone [https://github.com/seanxsavage1/Using-LLMs-to-Analyze-Engagement-in-CT-via-Computational-Physics-Essays.git](https://github.com/seanxsavage1/Using-LLMs-to-Analyze-Engagement-in-CT-via-Computational-Physics-Essays.git)
   cd Using-LLMs-to-Analyze-Engagement-in-CT-via-Computational-Physics-Essays
   pip install -r requirements.txt
   ```

2. **Set your OpenAI API key** *(only required if re-running API-calling steps in `Github_1`, `Github_2`, or `Github_4`)*:
   ```bash
   export OPENAI_API_KEY="your-api-key-here"
   ```
   *(Windows PowerShell: `$env:OPENAI_API_KEY="your-api-key-here"`)*

---

## License & Funding

* **License:** Source code in `Python Files/` is licensed under the **MIT License**; instructional materials, rubric prompts, and de-identified derived datasets are licensed under **CC BY 4.0** (see `LICENSE` for details).
* **Acknowledgments:** This material is based upon work supported in part by the U.S. National Science Foundation under Grant **NSF-2300645**.
