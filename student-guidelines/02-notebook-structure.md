[Home](../README.md) / [Student Guidelines](README.md) / **2. Structuring Your Lab Notebook**

# 2. Structuring Your Lab Notebook

> **At a Glance**  
> **Estimated Time:** 10 minutes · **Prerequisites:** A cloned notebook repository ([Step 1](01-getting-started.md))  
> **Learning Outcomes (LO 2 & LO 3):** Explain why predictable folders and templates improve reproducibility, and evaluate how folder structures adapt across courses and projects.

---

## Why Structure Matters

A predictable folder layout saves hours over a semester — for you, your lab partners, and your instructor. When every file lives in an expected folder with a chronological name, anyone can trace an experiment from protocol → raw data → final figure in seconds.

> [!NOTE]
> **Already see folders in your repository?** If your instructor built your notebook from a template or shared course repository (such as a `Notebooks/` or `experiments/` layout), **keep your course's structure** and follow any course-specific naming rules. Only run the setup commands below if you started with an empty repository.

---

## Recommended Folder Layout

```text
notebook-your-name/
├── README.md                  ← front page & project overview (update weekly)
├── experiments/               ← one Markdown file per lab session or experiment
│   ├── 2026-09-14_pcr-optimization.md
│   └── ...
├── data/                      ← untouched raw data files (CSV, gel images, spectra)
│   ├── 2026-09-14_gel-image.png
│   └── ...
├── protocols/                 ← reusable, versioned step-by-step SOPs
│   └── protocol-16s-colony-pcr.md
├── references/                ← literature summaries, paper notes, citations
│   └── lane-1991-16s-primers.md
├── summaries/                 ← weekly or milestone reflection summaries
│   └── 2026-W37_weekly.md
└── templates/                 ← starter templates copied into new entries
    ├── experiment-entry.md
    ├── weekly-summary.md
    └── protocol-template.md
```

---

## File Naming Conventions

Consistent naming ensures files sort automatically in chronological order across Windows, macOS, Linux, and GitHub:

| Folder | Standard Pattern | Example | Purpose |
| :--- | :--- | :--- | :--- |
| `experiments/` | `YYYY-MM-DD_short-title.md` | `2026-09-14_pcr-optimization.md` | Individual lab session entries |
| `data/` | `YYYY-MM-DD_description.ext` | `2026-09-14_gel-image.png` | Raw datasets, images, instrument exports |
| `protocols/` | `protocol-name.md` | `protocol-western-blot.md` | Reusable lab procedures |
| `references/` | `author-YYYY-keyword.md` | `smith-2024-crispr.md` | Paper notes and background reading |
| `summaries/` | `YYYY-WXX_weekly.md` | `2026-W37_weekly.md` | Weekly or milestone progress reports |

**Three golden naming rules:**
1. **Use lowercase letters and hyphens** instead of spaces (`pcr-optimization.md`, not `PCR Optimization final v2.md`).
2. **Lead with ISO dates (`YYYY-MM-DD`)** on experiments and data so files sort chronologically by default.
3. **Follow course overrides if specified:** Some lab courses ask for a specific submission prefix (for example, `Lab-1-YourName-YYYY-MM-DD.md`). When in doubt, follow your syllabus.

---

## Maintaining Your Notebook `README.md`

Your repository's root `README.md` is the **table of contents and dashboard** of your notebook — and the first page your instructor sees. Keep it updated with:

- **Project or Course Title** and a 2–3 sentence summary.
- **Your Name, Lab Partner(s), and Term.**
- **Key Objectives** — what questions are you investigating?
- **Current Status** — updated weekly with links to your latest entries.

---

## Setting Up the Folder Structure *(If Starting from Scratch)*

Git does not track completely empty folders, so placing a tiny `.gitkeep` placeholder file inside each folder ensures GitHub displays all folders immediately.

<details>
<summary><strong>macOS / Linux / Windows Git Bash</strong> — Click to expand</summary>

Replace `notebook-your-name` with your actual cloned folder name:

```bash
cd notebook-your-name

mkdir -p experiments data protocols references summaries

# Create placeholder files so Git tracks the empty folders
touch experiments/.gitkeep data/.gitkeep protocols/.gitkeep \
      references/.gitkeep summaries/.gitkeep

git add .
git commit -m "Initialize notebook folder structure"
git push
```

</details>

<details>
<summary><strong>Windows PowerShell</strong> — Click to expand</summary>

```powershell
cd notebook-your-name

New-Item -ItemType Directory -Force experiments, data, protocols, references, summaries | Out-Null
foreach ($dir in "experiments","data","protocols","references","summaries") {
  New-Item -ItemType File -Force "$dir/.gitkeep" | Out-Null
}

git add .
git commit -m "Initialize notebook folder structure"
git push
```

</details>

---

## Evaluate Your Templates (LO 3)

Before diving into your first lab session, explore the **[Templates & Evaluation Guide](../templates/README.md)** to compare which template features matter most for your specific course or research project.

---

## Verification Checklist

- [ ] You understand the purpose of `experiments/`, `data/`, `protocols/`, `references/`, and `summaries/` (or your course's equivalent folders).
- [ ] Your repository `README.md` includes your name, course/project, and objectives.
- [ ] You know your course's required file-naming convention.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [1. Getting Started](01-getting-started.md) | [2. Structuring Your Lab Notebook](#2-structuring-your-lab-notebook) | [3. Recording Experiments](03-recording-experiments.md) |
