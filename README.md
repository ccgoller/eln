<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Electronic Lab Notebooks on GitHub — A practical, accessible guide for reproducible lab documentation built for students, instructors, and teaching assistants." src="assets/banner-light.svg" width="100%">
</picture>

# Electronic Lab Notebooks (ELNs) in the Lab

[![License: MIT](https://img.shields.io/badge/License-MIT-0284c7.svg)](LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.25334%2FZ6TY--AA95-0d9488.svg)](https://doi.org/10.25334/Z6TY-AA95)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%20Minded-0f766e.svg)](ACCESSIBILITY.md)
[![Version](https://img.shields.io/badge/Version-3.0-cc0000.svg)](CITATION.md)

> A practical, accessible guide for using GitHub as an **Electronic Lab Notebook (ELN)** in undergraduate courses and research labs — created collaboratively by instructors, teaching assistants, and students at NC State University and beyond!

**Authors:**  
**Carlos C. Goller** — Teaching Professor, Department of Biological Sciences, NC State University, Raleigh, NC  
**Shruti Vivek Kulkarni, Soham Gundewar, Camila Loyola Padilla** — Graduate Teaching Assistants, NC State University, Raleigh, NC

---

## Quick Navigation

| I am a... | Start Here | What You'll Find |
| :--- | :--- | :--- |
| **Student** | [Student Guidelines](student-guidelines/README.md) | Step-by-step GitHub setup, VS Code & CLI workflows, notebook organization, and recording entries |
| **Instructor or TA** | [Instructor Setup Guide](instructor-setup/README.md) | Course deployment models, organization & template setup, bulk student provisioning, and grading rubrics |
| **Template Explorer** | [Templates & Evaluation Guide](templates/README.md) | Ready-to-use templates, a worked example entry, and a framework for evaluating templates across use cases |
| **Troubleshooting** | [Frequently Asked Questions](FAQ.md) | Quick fixes for Git, SSH, VS Code, file sizes, Markdown, and instructor permissions |

---

## What Is an Electronic Lab Notebook?

An **electronic lab notebook (ELN)** is a digital record of what you did in the lab, what you saw, and what you think it means. Instead of a paper notebook, you write short entries in plain text and save them on **GitHub**, a free website that keeps every version of your work.

You do **not** need to know how to code. If you can write a lab report, you can keep a GitHub notebook.

---

## 5-Minute Quick Start

> [!TIP]
> **New to GitHub?** Every guide gives step-by-step instructions with point-and-click options (VS Code, the GitHub web editor, or GitHub Desktop). Command-line steps are always optional.

1. **Pick your path:** [Student Guidelines](student-guidelines/README.md) or [Instructor Setup Guide](instructor-setup/README.md).
2. **See what a good entry looks like:** Read the [worked example entry](templates/example-experiment-entry.md).
3. **Save your first entry:** Write a practice entry and make your first *commit* (a saved, time-stamped snapshot of your work).

---

## Why Use GitHub as a Lab Notebook?

Paper notebooks are hard to search, hard to share, and easy to lose. GitHub fixes these problems with free tools used by scientists everywhere:

| Benefit | What It Means for You |
| :--- | :--- |
| **Automatic history** | Every save (a *commit*) records who changed what, when, and why. Nothing is ever erased. |
| **Works anywhere, for decades** | Entries are plain-text **Markdown** (`.md`) files that any device can open. |
| **Ready-made templates** | Templates give every entry the same helpful structure: materials, methods, results, and reflection. |
| **Easy feedback** | Instructors and classmates can comment on specific lines using **Issues**, **commit comments**, and **pull requests**. |
| **Skills employers value** | You practice version control and open science, which are used in research, biotech, and data science. |

---

## Learning Outcomes & Resource Map

After using this resource, you will be able to:

| # | Learning Outcome | Where You Practice It | How It Is Assessed |
| :---: | :--- | :--- | :--- |
| **LO 1** | **Describe** the use of GitHub as a platform for reproducible laboratory documentation. | [Why GitHub as an ELN](#why-use-github-as-a-lab-notebook), [Student Guidelines](student-guidelines/README.md), [Best Practices](student-guidelines/04-best-practices.md) | Entry metadata, raw-data immutability, transparent error tracking via Issues |
| **LO 2** | **Explain** the importance of a lab notebook *template* and the process of *committing* changes. | [Getting Started](student-guidelines/01-getting-started.md), [Notebook Structure](student-guidelines/02-notebook-structure.md), [Recording Experiments](student-guidelines/03-recording-experiments.md) | Consistent folder layout, meaningful commit messages, timely per-session commits |
| **LO 3** | **Evaluate** templates to determine features and requirements for several different courses, research projects, and use cases. | [Templates & Evaluation Guide](templates/README.md), [Create a Template Repository](instructor-setup/02-template-repository.md) | Template comparison activity and customized course/project template selection |

---

## How It Works

1. Your instructor shares a **template** with folders and prompts.
2. You get your own **notebook repository** (a project folder on GitHub).
3. You **record** each experiment and add your data.
4. You **commit and push** to save a time-stamped snapshot.
5. Your instructor or TA gives **feedback**, and you improve your next entry.

```mermaid
flowchart LR
    A["Instructor Template<br/>(Structure & Prompts)"] --> B["Student Notebook Repo<br/>(Private or Forked Copy)"]
    B --> C["Record Experiment<br/>(Edit + Add Raw Data)"]
    C --> D["Commit & Push<br/>(Timestamped Snapshot)"]
    D --> E["Review & Feedback<br/>(Issues, Comments, Rubric)"]
    E -.->|Iterative improvement| C
```

*Text description of the diagram:* The steps above form a loop: template, personal notebook, record, commit and push, feedback, then back to recording.

---

## Student Pathway

Start here if you are new to GitHub. No prior experience is needed.

Begin with the **[Student Guidelines Overview](student-guidelines/README.md)**:

| Step | Guide | Est. Time | What You Will Accomplish |
| :---: | :--- | :---: | :--- |
| **1** | [Getting Started with GitHub](student-guidelines/01-getting-started.md) | 20–30 min | Create a GitHub account, set up your repository, install VS Code/Git, and make your first commit |
| **1b** | [SSH Key Setup (Optional Troubleshooting)](student-guidelines/01b-ssh-setup.md) | 10 min | Resolve enterprise or HTTPS authentication issues using an SSH key |
| **2** | [Structuring Your Lab Notebook](student-guidelines/02-notebook-structure.md) | 10 min | Organize folders, follow ISO file-naming conventions, and maintain your notebook `README.md` |
| **3** | [Recording Experiments](student-guidelines/03-recording-experiments.md) | 15 min | Write thorough entries, format scientific Markdown, link raw data, and craft clear commit messages |
| **4** | [Best Practices](student-guidelines/04-best-practices.md) | 10 min | Build reproducible, FAIR, and accessible documentation habits for every lab session |

---

## Instructor Pathway

Start here to set up, manage, and grade student notebooks for a course or research group.

Begin with the **[Instructor Setup Overview](instructor-setup/README.md)**:

| Step | Guide | Est. Time | What You Will Accomplish |
| :---: | :--- | :---: | :--- |
| **1** | [Create a GitHub Organization](instructor-setup/01-create-organization.md) | 10 min | Set up a shared course/lab workspace with privacy-conscious default permissions |
| **2** | [Create a Template Repository](instructor-setup/02-template-repository.md) | 15 min | Build a reusable starter notebook tailored to your course's learning outcomes |
| **3** | [Invite Students & Provision Repos](instructor-setup/03-invite-students.md) | 10–20 min | Onboard students via Web UI, GitHub CLI scripts, GitHub Classroom, or shared forks |
| **4** | [Review and Grade Notebooks](instructor-setup/04-review-notebooks.md) | 15 min | Configure feedback labels, inspect commit history, and grade with an outcomes-aligned rubric |

---

## Templates & Assessment Tools

All templates are free to customize for intro labs, course-based research (CUREs), independent research, or computational courses.

Start with the **[Templates & Template Evaluation Guide](templates/README.md)** to compare features across use cases:

| Resource | Purpose |
| :--- | :--- |
| [Templates & Evaluation Guide](templates/README.md) | Framework and comparison matrix for evaluating ELN templates (LO 3) |
| [Experiment Entry Template](templates/experiment-entry.md) | Record a single lab session, materials, protocol, observations, results, and discussion |
| [Worked Example: Experiment Entry](templates/example-experiment-entry.md) | Complete sample entry showing strong scientific detail, alt text, and data linkage |
| [Weekly Summary Template](templates/weekly-summary.md) | Synthesize weekly progress, challenges, hours, and next-week priorities |
| [Reusable Protocol Template](templates/protocol-template.md) | Document versioned standard operating procedures (SOPs) in `protocols/` |
| [ELN Assessment Rubric](templates/rubric.md) | Ready-to-use 4-level grading rubric aligned to course learning outcomes |
| [MB 360 Course Notebooks (External Example)](https://github.com/ncstate-cos/mb360/tree/main/Notebooks) | Real-world CURE lab notebook templates from NC State University's MB 360 course |

---

## Frequently Asked Questions

Common questions and step-by-step fixes are organized in the **[FAQ](FAQ.md)**:

| Topic | Common Issues Covered |
| :--- | :--- |
| **GitHub Account & Access** | Creating accounts, 2FA, missing organization invitations, restricted accounts |
| **Git & Authentication** | Password rejection, Personal Access Tokens, SSH keys, VS Code sync issues |
| **Committing & Pushing** | Non-fast-forward errors, wrong branch, unsaved vs. uncommitted changes |
| **Files, Images & Data** | File size limits, Git LFS, broken image paths, sensitive/regulated data |
| **Instructor Workflows** | GitHub Education verification, bulk provisioning scripts, branch protection, grading |

---

## Accessibility Commitment

We strive to make every guide and template in this repository accessible to all learners and educators:

- Clear, logical heading hierarchy (one `#` title per page, without skipped levels).
- Descriptive link text that makes sense out of context.
- Meaningful alt text for all images and text summaries for visual diagrams.
- No reliance on color alone to convey meaning.
- Plain language, scannable checklists, and copy-paste-ready commands.

We are *still learning!* If you encounter any accessibility barrier, please open an issue or review [ACCESSIBILITY.md](ACCESSIBILITY.md).

---

## Contributing

Contributions from students, instructors, and open-science educators are warmly welcome — especially improvements to clarity, pedagogy, templates, and accessibility.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before submitting changes.

---

## About this Project

This ELN resource was developed as part of the **[OCTOPUS Project: Open Collaboration for Transformative Open Pedagogy to support Undergraduate Open Science Education](https://qubeshub.org/community/groups/octopus)**. We gratefully acknowledge support for graduate students from the **[NC State University Libraries Alt-Textbook](https://www.lib.ncsu.edu/do/open-education/alt-textbook)** program and their continued commitment to open and accessible education.

We have also received support from the **[Open Research Community Accelerator (ORCA)](https://www.orcaopen.org/)** to promote open science adoption through systems-level collaboration. This project is a collaborative effort involving the **RIOS Institute** (for a racially-just, inclusive, and open STEM education) and the **BioQUEST Curriculum Consortium**, an education non-profit supporting undergraduate STEM faculty engaged in curriculum reform.

---

## License & Citation

- **License:** [MIT License](LICENSE) — free to use, remix, and adapt with attribution.
- **Citation:** See [CITATION.md](CITATION.md) for formatted citations and BibTeX, or use GitHub's **"Cite this repository"** button (powered by [CITATION.cff](CITATION.cff)).

> Goller, C., Vivek Kulkarni, S., Gundewar, S., & Loyola Padilla, C. (2026). *Promoting Open Science & Open Education through Accessible and Electronic Lab Notebooks*. OCTOPUS - Open Science and Open Pedagogy Project (Version 3.0). QUBES Educational Resources. https://doi.org/10.25334/Z6TY-AA95
