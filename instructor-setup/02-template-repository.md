[Home](../README.md) / [Instructor Setup](README.md) / **Step 2 — Create a Template Repository**

# Step 2 — Create a Template Repository

> **At a Glance**  
> **Estimated Time:** 15 minutes · **Output:** A reusable `notebook-template` repository  
> **Aligned Outcomes (LO 2 & LO 3):** Design a structured starter notebook tailored to your course's specific experimental and assessment requirements.

A **template repository** packages your folder layout, starter `README.md`, entry templates, and `.gitignore` into one reusable blueprint so every student starts Week 1 ready to document experiments cleanly.

> [!TIP]
> **Evaluate before you copy (LO 3):** Before adding templates, review the **[Templates & Evaluation Guide](../templates/README.md)** to decide which sections are essential for your course type (Introductory Lab, CURE, Independent Research, or Computational Lab).

---

## 2.1 Create the Repository

1. Open your GitHub Organization page (or personal account if using the Fork model) and select **New repository**.
2. Fill in the repository settings:
   - **Repository name:** `notebook-template` (or `[course-code]-notebook-template`).
   - **Description:** `Starter template for student Electronic Lab Notebooks`.
   - **Visibility:** **Private** (recommended inside an Organization) or **Public** (if using the Fork model or sharing openly as an OER).
3. Check **Add a README file** and select **Create repository**.

---

## 2.2 Enable the "Template repository" Setting

1. Inside your new repository, go to **Settings → General**.
2. Check the **Template repository** box (GitHub saves this setting automatically).

This enables one-click or automated CLI creation of identical student notebooks in [Step 3](03-invite-students.md) without carrying over your template's messy setup commit history.

---

## 2.3 Add the Standard Folder Structure

Clone your template repository locally and create the recommended folders (with `.gitkeep` placeholders so Git tracks empty directories):

```bash
git clone https://github.com/your-org/notebook-template.git
cd notebook-template

mkdir -p experiments data protocols references summaries templates
touch experiments/.gitkeep data/.gitkeep protocols/.gitkeep \
      references/.gitkeep summaries/.gitkeep

git add .
git commit -m "Initialize standard ELN folder structure"
git push
```

---

## 2.4 Customize the Student `README.md`

Replace the placeholder `README.md` with a clean student-facing front page:

```markdown
# Lab Notebook — [Student Name]

**Course / Lab:** [Course Code & Name]  
**Instructor / TA:** [Names]  
**Term:** [Semester and Year]  

---

## Project Overview

_Briefly describe your research question or course objectives (2–4 sentences)._

---

## Notebook Contents

| Folder | What Goes Here |
| :--- | :--- |
| `experiments/` | Dated experiment entries (`YYYY-MM-DD_short-title.md`) |
| `data/` | Unmodified raw data files (CSV, images, instrument outputs) |
| `protocols/` | Reusable step-by-step protocols |
| `references/` | Literature notes and citations |
| `summaries/` | Weekly or milestone summaries |
| `templates/` | Starter templates to copy for each new entry |

---

## Recent Progress

_Update this section weekly with links to your latest entries._
```

Commit and push:

```bash
git add README.md
git commit -m "Add student-facing README template"
git push
```

---

## 2.5 Add Starter Entry Templates (and an Example)

Copy the templates your course needs from this ELN repository into your template's `templates/` folder. Including the worked example helps students understand your quality expectations immediately!

```bash
cp /path/to/eln/templates/experiment-entry.md templates/
cp /path/to/eln/templates/weekly-summary.md templates/
cp /path/to/eln/templates/protocol-template.md templates/
cp /path/to/eln/templates/example-experiment-entry.md templates/

git add templates/
git commit -m "Add experiment, weekly summary, protocol templates and worked example"
git push
```

*(Customize `templates/experiment-entry.md` to add course-specific metadata such as **Isolate ID**, **Lab Section**, or **Software Environment** before provisioning student repos.)*

---

## 2.6 Add a `.gitignore` File

Prevent operating-system clutter and temporary editor files from polluting student commits:

```gitignore
# macOS
.DS_Store

# Windows
Thumbs.db
Desktop.ini

# Editor / IDE
.vscode/

# Jupyter & Python
.ipynb_checkpoints/
__pycache__/
*.pyc

# R
.Rhistory
.RData
.Rproj.user/
```

Commit and push:

```bash
git add .gitignore
git commit -m "Add .gitignore for OS and analysis tool temporary files"
git push
```

---

## Verification Checklist

Before provisioning student notebooks, confirm:

- [ ] Repository is live at `github.com/your-org/notebook-template`.
- [ ] **Template repository** is checked under **Settings → General**.
- [ ] Standard folders (`experiments/`, `data/`, `protocols/`, `references/`, `summaries/`, `templates/`) appear on GitHub.
- [ ] Starter templates are customized for your course learning outcomes.
- [ ] `.gitignore` is committed.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Step 1: Create Organization](01-create-organization.md) | [Step 2: Template Repository](#step-2--create-a-template-repository) | [Step 3: Invite Students](03-invite-students.md) |
