[Home](../README.md) / [Student Guidelines](README.md) / **4. Best Practices**

# 4. Best Practices for Reproducible Lab Notebooks

> **At a Glance**  
> **Estimated Time:** 10 minutes · **Learning Outcomes (LO 1, LO 2 & LO 3):** Apply reproducible, FAIR, and accessible documentation habits that make your notebook valuable to your future self, collaborators, and reviewers.

---

## 1. Commit Early and Often

Think of each `git commit` as a **timestamped snapshot** in your scientific record. Aim for **at least one commit per lab session** — and ideally small commits at natural milestones:

- **Before lab:** Commit your planned entry (objective, hypothesis, materials).
- **During lab:** Commit intermediate notes or raw instrument exports during a pause.
- **After lab:** Commit completed results, discussion, and next steps.
- **On revisions:** Even fixing a typo or mislabeled unit deserves a clear commit message.

---

## 2. Write for Your Future Self (and a Stranger)

Assume that six months from now you — or a new lab member — will need to repeat your experiment using **only** your notebook. Always record:

- Full reagent names, catalog/lot numbers, and exact concentrations.
- Specific instrument models and settings (avoid vague phrases like *"standard settings"*).
- Relevant environmental context (incubator temperature, room humidity, growth duration).
- **Reasoning behind decisions** — explain *why* you changed a volume or repeated a control, not just *what* you did.

---

## 3. Never Delete or Overwrite Raw Data

Treat raw files in `data/` as **read-only** once committed. Keeping raw data untouched is a cornerstone of **FAIR** (Findable, Accessible, Interoperable, Reusable) and reproducible science:

- Save cleaned, normalized, or annotated derivatives as **new files** (for example, keep `2026-09-14_plate-raw.csv` untouched and save `2026-09-14_plate-normalized.csv`).
- Record which script, formula, or software generated the processed file.

---

## 4. Document Corrections Transparently with GitHub Issues

Mistakes happen in real science — hiding them breaks the audit trail! If you discover an error in a previous entry (such as a miscalculated dilution or swapped sample label):

1. Open a **GitHub Issue** in your repository describing the error and how it was identified.
2. Fix the entry in a **new commit** that references the issue number — for example:
   ```text
   Fix dilution factor in 2026-09-14 entry from 1:10 to 1:100 (closes #3)
   ```
3. GitHub automatically links the Issue to the commit and closes it, creating a clean, transparent correction log.

---

## 5. Make Every Entry Accessible

Accessible lab notebooks are easier for **everyone** to read, search, and reuse (see our full [Accessibility Guidelines](../ACCESSIBILITY.md)):

- **Write meaningful alt text** for every gel photo, microscopy image, or plot — describe *what the image shows scientifically*, not just `"gel.png"`.
- **Use Markdown tables instead of screenshots** of spreadsheets so values can be copied, searched, and read by assistive technologies.
- **Never rely on color alone** (for example, write `"Pass (green)"` or `"High growth (++ )"` rather than referring only to `"the red row"`).
- **Use clean heading levels** (`#` → `##` → `###`) without skipping levels.

---

## 6. Keep Your `README.md` Current

Your repository's root `README.md` is the front door of your notebook. Update it **weekly** with:

- Current project status and milestone progress.
- Links to your most recent experiment entries and weekly summaries.
- Major findings or open troubleshooting questions.

---

## 7. Use Branches for Parallel Experiments *(Optional / Advanced)*

When running two independent experiments in parallel — or drafting a major analysis before instructor sign-off — Git branches keep work neatly separated:

```bash
git checkout -b experiment/antibiotic-titration
# record work and commit as usual
git push -u origin experiment/antibiotic-titration
```

Once complete (or reviewed via a Pull Request), merge the branch into `main`.

---

## End-of-Session Checklist

Run through this 60-second checklist before leaving lab:

- [ ] All real-time observations, settings, and protocol deviations are recorded.
- [ ] Raw data files and figures are saved in `data/` and linked via working relative paths.
- [ ] Every embedded image has descriptive alt text.
- [ ] Results, discussion, and next steps are updated.
- [ ] Changes are staged, committed with a clear message, and **pushed** to GitHub.
- [ ] `README.md` is updated if a major milestone was reached.

---

## Self-Check Reflection (Aligned with Learning Outcomes)

Before finishing the Student Pathway, confirm you can answer these three questions in your own words:

1. **LO 1:** How do GitHub's commit history and read-only raw data practices improve scientific reproducibility compared to a paper notebook?
2. **LO 2:** Why is it important to use a structured template and commit at multiple checkpoints instead of uploading everything at the end of the semester?
3. **LO 3:** Which sections of [`templates/experiment-entry.md`](../templates/experiment-entry.md) are essential for your course, and what (if anything) would you adapt? *(Review the [Template Evaluation Guide](../templates/README.md) to compare use cases.)*

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [3. Recording Experiments](03-recording-experiments.md) | [4. Best Practices](#4-best-practices-for-reproducible-lab-notebooks) | [Templates & Evaluation Guide](../templates/README.md) |
