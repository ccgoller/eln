[Home](../README.md) / [Student Guidelines](README.md) / **3. Recording Experiments**

# 3. Recording Experiments

> **At a Glance**  
> **Estimated Time:** 15 minutes · **Prerequisites:** Notebook opened in VS Code or your preferred editor  
> **Learning Outcomes (LO 1 & LO 2):** Document experiments with reproducible scientific detail, attach raw data properly, and commit timestamped snapshots with meaningful messages.

**Every time** you work at the bench or analyze data, create or update an experiment entry. Want to see a finished model before starting? View the **[Worked Example Experiment Entry](../templates/example-experiment-entry.md)**.

---

## Before You Start an Experiment

1. **Create or open your entry file:**
   - If your course provides pre-made weekly lab files (e.g., in `Notebooks/`), open that week's file in VS Code.
   - Otherwise, copy [`templates/experiment-entry.md`](../templates/experiment-entry.md) into `experiments/` and name it using `YYYY-MM-DD_short-title.md`.
2. **Fill in the header metadata** right away: your name, lab partner(s), date (`YYYY-MM-DD`), course/project, and any sample or isolate ID.

<img width="612" height="281" alt="Example lab notebook entry header in VS Code showing fields for student name, lab partner, date, and isolate name" src="https://github.com/user-attachments/assets/3126c37a-4b93-49a1-a715-0d0b9f9916f4" />

3. **Rename the file if required by your course:** In VS Code, right-click the entry file in the Explorer sidebar and select **Rename**. Follow either the standard ISO pattern (`YYYY-MM-DD_short-title.md`) or your course's specified format (for example, `Lab-1-YourName-YYYY-MM-DD.md`).

<img width="316" height="194" alt="VS Code Explorer context menu showing the Rename option for a lab notebook Markdown file" src="https://github.com/user-attachments/assets/541e2fec-9822-48c0-b2cb-b9651d20312a" />

4. **Commit your plan before starting:** Save (`Cmd + S` / `Ctrl + S`), then **Stage → Commit → Push** following [Step 8 of Getting Started](01-getting-started.md#step-8--make-your-first-commit--push). Committing your objective and hypothesis *before* running the experiment demonstrates authentic scientific planning!

---

## During the Experiment

Record observations **in real time** rather than relying on memory later. Capture:

- **Exact materials & settings:** Concentrations, volumes, reagent lot numbers, incubation temperatures, and instrument settings.
- **Protocol deviations:** Note every change from the standard protocol and *why* you made it.
- **Unexpected observations:** Unusual colors, precipitates, bubbles, timing delays, or pipetting hiccups — these often become the key to troubleshooting later!
- **Timestamps:** Record actual start/stop times for time-sensitive steps.

---

## After the Experiment

1. **Complete Results and Discussion:** Summarize quantitative/qualitative outcomes, address your objective and hypothesis, and answer any course-specific reflection questions.
2. **Add raw data files (`.csv`, `.tif`, `.png`, etc.):** Drag and drop raw data files into your local **`data/`** folder on your computer (Finder on macOS or File Explorer on Windows).
3. **Confirm the files appear in VS Code:** Switch back to VS Code — your newly added data files will appear automatically inside `data/` in the Explorer panel.

<img width="312" height="182" alt="VS Code Explorer sidebar showing a newly added data file inside the notebook Data folder" src="https://github.com/user-attachments/assets/105e7188-8926-4e5d-97f4-a19d4416a7b0" />

4. **Link the data in your entry** (see below), then **Save → Stage → Commit → Push** so both your Markdown entry and data files are backed up on GitHub.

---

## Adding Images, Data Files, and Cross-References

Store binary files (images, datasets, instrument outputs) in `data/` and link them using **relative paths** from `experiments/`:

```markdown
<!-- Embed a figure WITH descriptive alt text -->
![1% agarose gel showing 1,500 bp PCR product in Lane 3 at 55 C](../data/2026-09-14_gel-image.png)

<!-- Link to a raw spreadsheet / CSV dataset -->
Raw plate reader output: [2026-09-14 OD600 readings (CSV)](../data/2026-09-14_od600-readings.csv)
```

> [!WARNING]
> **File size limits:** GitHub warns on files larger than **50 MB** and blocks files over **100 MB**. For large microscopy stacks, sequencing reads, or videos, ask your instructor about [Git LFS](https://git-lfs.com/) or institutional data storage — and record the external file location/DOI in your entry.

### Referencing Protocols & Earlier Entries

Avoid copying long protocols repeatedly. Store reusable procedures in `protocols/` using [`templates/protocol-template.md`](../templates/protocol-template.md) and link them:

```markdown
## Protocol

See [Protocol: Western Blot](../protocols/protocol-western-blot.md).  
**Deviations:** Used 10% SDS-PAGE gel instead of 12% for improved resolution of 120 kDa band.
```

You can also link directly to related entries in `experiments/`:

```markdown
Follows up on [2026-09-07 Initial 16S PCR](2026-09-07_initial-16s-pcr.md).
```

---

## Scientific Markdown Quick Reference

| Formatting Need | What to Type in Markdown | How It Renders |
| :--- | :--- | :--- |
| **Bold / Italic** | `**55 °C**` and `*E. coli*` | **55 °C** and *E. coli* |
| **Subscript / Superscript** | `H<sub>2</sub>O`, `10<sup>6</sup> CFU/mL` | H<sub>2</sub>O, 10<sup>6</sup> CFU/mL |
| **Task checklist** | `- [x] Autoclave media` / `- [ ] Inoculate` | Interactive checkboxes on GitHub |
| **Data table** | `\| Sample \| OD600 \|`<br>`\| :--- \| :---: \|`<br>`\| B4 \| 0.62 \|` | Clean formatted table with headers |
| **Inline code / IDs** | `` `SOIL-26-B4` `` | `SOIL-26-B4` |

> [!TIP]
> **Never paste a screenshot of a spreadsheet!** Upload the `.csv` file to `data/` and include a concise Markdown summary table in your entry so your numbers remain searchable and accessible to screen readers.

---

## Writing Meaningful Commit Messages

Your commit log acts as a **scientific timeline**. Write concise, action-oriented messages so you (and your instructor) can tell what happened at a glance:

**Pattern:** `<Action verb> <what>: <short title> — <key detail>`

| Effective Commit Message | Vague Commit Message (Avoid) |
| :--- | :--- |
| `Add entry: pcr-optimization — plan and materials` | `update` |
| `Complete entry: pcr-optimization — gel results and discussion` | `changes` |
| `Add raw data: od600 plate reader CSV for 2026-09-14` | `data` |
| `Fix primer concentration typo in 2026-09-14 entry (closes #2)` | `fix` |

---

## Verification Checklist

- [ ] Entry header includes date, author, lab partner(s), and sample/project ID.
- [ ] All protocol deviations and unexpected observations are recorded.
- [ ] Raw data files are stored in `data/` and linked via relative paths.
- [ ] Every embedded image has descriptive alt text.
- [ ] Commit message clearly describes what was added or changed, and commits are pushed to GitHub.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [2. Structuring Your Lab Notebook](02-notebook-structure.md) | [3. Recording Experiments](#3-recording-experiments) | [4. Best Practices](04-best-practices.md) |
