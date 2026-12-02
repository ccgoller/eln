[Home](../README.md) / [Templates](README.md) / **ELN Assessment Rubric**

# Electronic Lab Notebook (ELN) Assessment Rubric

This customizable rubric connects day-to-day notebook practices directly to the repository's **Learning Outcomes (LO 1–LO 3)**. Instructors and teaching assistants can copy, weight, or simplify criteria to fit introductory courses, CUREs, or independent research labs.

> [!TIP]
> **Share this rubric on Day 1.** When students see how completeness, commit history, raw-data integrity, and reflection are evaluated up front, notebook quality improves dramatically.

---

## Grading Rubric (4 Performance Levels)

| Criterion (Aligned Outcome) | Exemplary (4) | Proficient (3) | Developing (2) | Incomplete / Missing (1) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Completeness & Timeliness** *(LO 1, LO 2)* | Entry exists for every scheduled session; commits are made on or near the day of work; `README.md` is regularly updated. | Nearly all sessions documented; most commits occur within 48 hours of lab; `README.md` mostly current. | Several sessions missing or back-filled in bulk right before deadlines; `README.md` rarely updated. | Major gaps in entries; little evidence of ongoing documentation during the term. |
| **2. Reproducible Scientific Detail** *(LO 1)* | Materials, concentrations, lot numbers, instrument settings, and all protocol deviations are recorded so another scientist could replicate the work. | Core materials and steps are recorded with minor omissions in settings, concentrations, or deviations. | High-level summary only; missing key quantities, settings, or deviations needed for replication. | Insufficient detail to understand what procedures were actually performed. |
| **3. Data Integrity & Organization** *(LO 1, LO 2)* | Folder layout and ISO file naming (`YYYY-MM-DD_...`) are consistent; raw data files are committed untouched in `data/` and accurately linked. | Files are mostly organized and linked; raw data is present with minor naming or path inconsistencies. | Disorganized folders, broken relative links, or raw data missing/overwritten without explanation. | Raw data absent or unlinked; files scattered without coherent structure. |
| **4. Scientific Reflection & Discussion** *(LO 1)* | Separates raw observations from results and thoughtful discussion; addresses hypothesis, errors/troubleshooting, and actionable next steps. | Includes results and basic interpretation; mentions unexpected outcomes or next steps. | Lists results with minimal interpretation or misses clear connections to objectives/next steps. | Results or discussion sections left blank or copied without reflection. |
| **5. Version Control & Audit Trail** *(LO 2)* | Frequent, logical commits with descriptive messages (`Add entry: ...`, `Fix ...`); errors corrected transparently (e.g., via Issues or clear commit notes). | Regular commits with understandable messages; occasional vague messages (e.g., `"update"`). | Infrequent bulk commits or vague commit messages that obscure history. | Single end-of-term dump or no meaningful use of Git version history. |
| **6. Accessibility & Communication** *(LO 1, LO 3)* | Clean Markdown formatting (valid headings, properly formatted tables, descriptive alt text for every figure, plain text instead of data screenshots). | Generally readable Markdown with minor formatting issues or occasional missing alt text. | Frequent broken tables/links, screenshots of tables instead of data files, or hard-to-scan layout. | Unformatted text walls or broken rendering that impedes review. |
| **7. Template Evaluation & Adaptation** *(LO 3 — optional assignment)* | Evaluates template features thoughtfully for the course/research context and justifies concrete adaptations to improve usability or reproducibility. | Identifies strengths and gaps in a template and suggests a reasonable customization. | Describes template sections superficially without connecting them to course/lab requirements. | Template used mechanically with unedited placeholder text left behind or evaluation skipped. |

---

## Suggested Weighting by Course Type

| Course Context | Recommended Focus | Suggested Cadence |
| :--- | :--- | :--- |
| **Introductory Lab Course** | Criteria 1, 2, 3, 4, 6 (lighter weight on Criteria 5 & 7) | Low-stakes Week 1 check + 2–3 checkpoints per term |
| **CURE (e.g., MB 360)** | All 7 criteria balanced equally | Biweekly formative Issues + midterm & final rubric score |
| **Independent Research / Capstone** | Heavy weight on Criteria 2, 3, 4, 5 + Weekly Summaries | Weekly check-in during lab meeting + end-of-term archive |

---

## Quick Feedback Snippet (Copy-Paste into a GitHub Issue)

```markdown
## ELN Checkpoint Feedback — [Week / Date]

**Strengths:**
- [e.g., Clear reagent table with lot numbers and well-linked gel image with alt text]

**Action Items Before Next Checkpoint:**
- [ ] [e.g., Add raw `.csv` file to `data/` and link it in `experiments/2026-09-14_...md`]
- [ ] [e.g., Use descriptive commit messages rather than "update"]

**Rubric Snapshot:** Completeness [ /4] · Detail [ /4] · Data [ /4] · Reflection [ /4] · Version Control [ /4] · Accessibility [ /4]
```

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Templates & Evaluation Guide](README.md) | [ELN Assessment Rubric](#electronic-lab-notebook-eln-assessment-rubric) | [Review & Grade Notebooks](../instructor-setup/04-review-notebooks.md) |
