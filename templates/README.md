[Home](../README.md) / **Templates & Evaluation Guide**

# Templates & Template Evaluation Guide

> **Aligned Learning Outcomes:**
> - **LO 2:** *Explain* the importance of a lab notebook template and the process of committing changes.
> - **LO 3:** *Evaluate* templates to determine features and requirements for several different courses, research projects, and use cases.

---

## Why Use a Lab Notebook Template?

A well-designed template is more than a blank form — it is a scaffold for reproducible science:

- **Consistency across entries:** Ensures critical metadata (date, experimenter, lot numbers, data links) is never forgotten during a busy lab session.
- **Lower cognitive load:** Lets students focus on scientific thinking and careful observation rather than deciding how to structure every page from scratch.
- **Faster, fairer review:** Allows instructors and collaborators to locate objectives, deviations, results, and reflections predictably.
- **Portability:** Plain-text Markdown templates work across GitHub, VS Code, GitHub Desktop, and any text editor.

---

## Available Templates & Examples

| File | Best For | Key Sections Included |
| :--- | :--- | :--- |
| [Experiment Entry Template](experiment-entry.md) | Daily lab sessions & single experiments | Metadata, Objective, Hypothesis, Materials/Lot #, Protocol, Observations, Results, Discussion, Next Steps |
| [Worked Example: Experiment Entry](example-experiment-entry.md) | Seeing what a strong entry looks like | Realistic PCR optimization entry demonstrating tables, deviations, alt text, and data linkage |
| [Weekly Summary Template](weekly-summary.md) | Multi-week projects, CUREs, & research labs | Weekly synthesis, completed entry index, troubleshooting log, questions, next-week priorities, hours |
| [Reusable Protocol Template](protocol-template.md) | Standard Operating Procedures (SOPs) in `protocols/` | Version history, safety notes, reagents/equipment, numbered steps, quality-control checkpoints |
| [ELN Assessment Rubric](rubric.md) | Instructors & TAs grading ELNs | 4-level rubric explicitly aligned with LO 1, LO 2, and LO 3 |
| [MB 360 Course Notebooks (External)](https://github.com/ncstate-cos/mb360/tree/main/Notebooks) | CURE biology lab inspiration | Real-world undergraduate microbiology lab templates from NC State University |

---

## How to Evaluate an ELN Template (Framework)

Not every course or research lab needs the same template. Too few sections lead to missing details; too many sections create busywork that discourages authentic note-taking.

Use these **6 evaluation criteria** to assess whether a template fits your context:

| Criterion | Questions to Ask When Evaluating a Template |
| :--- | :--- |
| **1. Metadata & Attribution** | Does it clearly capture Date (ISO `YYYY-MM-DD`), Author, Lab Partner(s), Course/Project, and Sample or Isolate ID? |
| **2. Reproducibility & Detail** | Does it prompt for reagent lot numbers, concentrations, instrument settings, and *deviations* from a protocol? |
| **3. Data & File Linkage** | Does it provide a structured place to link raw data files (`../data/...`), analysis scripts, and figures? |
| **4. Scientific Reflection** | Does it separate raw **Observations** from **Results** and **Discussion** (interpretation, troubleshooting, next steps)? |
| **5. Accessibility & Clarity** | Are headings hierarchical (`#` → `##`), tables cleanly formatted with headers, and prompts written in plain language? |
| **6. Fit & Cognitive Load** | Can a student realistically complete the template within the allotted lab time without redundant fields? |

---

## Use-Case Comparison Matrix

Use this matrix to choose or customize template features for your specific course or lab setting:

| Template Feature | Introductory Lab Course | CURE (e.g., MB 360) | Independent Undergrad / Grad Research | Computational / Bioinformatics Lab |
| :--- | :---: | :---: | :---: | :---: |
| **Date, Author & Partner Metadata** | Essential | Essential | Essential | Essential |
| **Sample / Isolate / Strain ID** | Optional | Essential | Essential | Dataset ID / Accession |
| **Guided Pre-Lab / Hypothesis Prompt** | Essential | Recommended | Recommended | Research Question |
| **Reagent Lot # & Instrument Settings** | Simplified | Essential | Essential | Software Versions & Parameters |
| **Protocol Link + Deviations Box** | Essential | Essential | Essential | Pipeline / Script Link |
| **Time-Stamped Observation Log** | Recommended | Essential | Essential | Run Log / Seed Values |
| **Raw Data File Links (`data/`)** | Essential | Essential | Essential | Input & Output Paths / Checksums |
| **Guided Discussion Questions** | Essential | Recommended | Open-Ended Reflection | Interpretation & Limitations |
| **Weekly Summary Template** | Optional | Recommended | Essential | Recommended |
| **Hours Logged** | Not Needed | Optional | Often Required | Optional |

> [!TIP]
> **Start lean and iterate.** Instructors can begin with [Experiment Entry Template](experiment-entry.md), remove unused sections for introductory labs, or add course-specific fields (such as **Isolate ID**, **Biosafety Level**, or **Software Environment**) in their [Template Repository](../instructor-setup/02-template-repository.md).

---

## Classroom Activity: Evaluate & Customize a Template

Instructors can assign this 15–20 minute Week 1 activity to directly assess **Learning Outcome 3**:

1. **Inspect two templates:** Have students compare this repository's [Experiment Entry Template](experiment-entry.md) with a course-specific example (such as [MB 360 Notebooks](https://github.com/ncstate-cos/mb360/tree/main/Notebooks)) or the [Weekly Summary Template](weekly-summary.md).
2. **Score using the 6 criteria above:** In pairs or small groups, identify two strengths and one potential gap in each template for your specific course or research project.
3. **Propose one improvement:** Ask each student to open a GitHub Issue or edit their notebook's template proposing **one concrete section they would add, modify, or remove** — with a 2–3 sentence justification tied to reproducibility or usability.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Main README](../README.md) | [Templates & Evaluation Guide](#templates--template-evaluation-guide) | [Experiment Entry Template](experiment-entry.md) |
