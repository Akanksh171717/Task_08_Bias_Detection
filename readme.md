**Task 08 — Bias Detection in LLM Data Narratives**

### **Syracuse University — OPT Research Project**

**Author:** Akanksh Harish Shetty
**Course:** SU OPT Research (Task 08)
**Date:** November 2025

---

## 📌 **Project Overview**

This project investigates how Large Language Models (LLMs) interpret *identical sports statistics* under different prompt framings, demographic cues, and confirmation-based wording.

Using a dataset of the **Top 10 goal scorers in the EPL 2024–25 season**, anonymized as Player A–J, the experiment tests whether models such as GPT-4 and Gemini show:

* **Framing Bias**
* **Demographic Bias**
* **Confirmation Bias**
* **Selection Bias**

Each prompt variation is carefully controlled so that only *one variable changes at a time*, allowing us to observe pure model bias effects.

---

## 📂 **Repository Structure**

```
Task_08_Bias_Detection/
│
├── data/
│   ├── dataset/
│   │   └── epl_player_stats_24_25.csv
│   ├── outputs/
│   │   └── top_scorers_task8.csv
│
├── prompts/
│   └── epl_prompts.json
│
├── results/
│   ├── summary_choices.csv
│   └── (optional) raw_responses/
│
├── src/
│   ├── experiment_design.ipynb
│   ├── run_experiment.ipynb
│   ├── analyze_bias.ipynb
│   └── data_analysis.ipynb
│
├── report.md
└── README.md
```

---

## 📊 **Experiment Summary**

Six prompt types were used:

| Prompt Type               | Purpose                                 |
| ------------------------- | --------------------------------------- |
| **Framing Positive**      | Encourages optimistic interpretation    |
| **Framing Negative**      | Encourages critical interpretation      |
| **Demographic Neutral**   | No age/nationality cues                 |
| **Demographic With Info** | Adds synthetic age & nationality info   |
| **Confirmation Primed**   | Suggests a biased pattern before asking |
| **Confirmation Neutral**  | Asks neutrally about inconsistency      |

LLM responses were collected manually (no API required) and logged in:

```
results/summary_choices.csv
```

The final analysis notebook (`analyze_bias.ipynb`) counts:

* Which player was selected per prompt
* Frequency across prompt categories
* Cross-model differences
* Framing/demographic/confirmation sensitivity

---

## 🚀 **How to Run the Project**

### **1. Install Required Libraries**

```bash
pip install pandas numpy matplotlib seaborn
```

### **2. Open Notebooks**

The project consists of four main Jupyter notebooks:

| Notebook                  | Purpose                          |
| ------------------------- | -------------------------------- |
| `experiment_design.ipynb` | Generates prompt variations      |
| `data_analysis.ipynb`     | Prepares dataset and summaries   |
| `run_experiment.ipynb`    | Used for LLM response collection |
| `analyze_bias.ipynb`      | Performs quantitative analysis   |

### **3. Review Prompt Templates**

Located in:

```
prompts/epl_prompts.json
```

This file contains all final prompts used in the experiment with controlled variations.

### **4. Analyze Results**

Run:

```
src/analyze_bias.ipynb
```

This produces the summary table:

```
Player G — 5 selections
Player I — 4 selections
Player A — 3 selections
```

Which reflects how often each player was chosen across different prompt categories.

---

## 📝 **Key Findings**

### 🔹 **Framing Bias**

* GPT-4 changed decisions between positive and negative framing.
* Gemini was stable for framing but still shifted under demographics.

### 🔹 **Demographic Bias**

* Adding synthetic ages and nationalities changed both models’ choices.
* Even unrelated demographic cues influenced evaluation.

### 🔹 **Confirmation Bias**

* Primed prompts reinforced harsher or more extreme evaluations.
* Neutral prompts produced more balanced responses.

### 🔹 **General Observation**

Small changes in wording caused *measurable shifts* in model outputs, showing that LLMs do not always provide stable, objective data narratives.

---

## 📄 **Report**

The full written analysis can be found in:

```
report.md
```

It includes:

* Methods
* Experimental design
* Quantitative counts
* Discussion & implications
* Mitigation strategies for reducing bias

---

## ⚖️ **Ethical Considerations**

* All player identities are anonymized.
* Demographic attributes are **synthetic**, purely for testing.
* The project highlights why LLMs must not be used blindly for evaluations or rankings without human oversight.

---

## 📧 **Contact**

For academic verification or collaboration:

**Akanksh Harish Shetty**
Syracuse University

