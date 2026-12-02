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

> A practical, accessible guide for using GitHub as an **Electronic Lab Notebook (ELN)** in undergraduate courses and research labs — created collaboratively by instructors, teaching assistants, and students at NC State University.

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

## Why Use GitHub as an Electronic Lab Notebook?

Traditional paper notebooks are hard to search, difficult to share remotely, and easy to lose. GitHub solves these challenges using open, plain-text tools widely adopted across modern science:

| Benefit | How GitHub Supports Reproducible Science |
| :--- | :--- |
| **Automatic Version History** | Every `commit` records *who* made a change, *when*, and *why* — creating a transparent audit trail without erasing prior work. |
| **Open & Future-Proof Format** | Entries are written in plain-text **Markdown** (`.md`), readable on any device decades from now without proprietary software lock-in. |
| **Structured Templates** | Reusable templates standardize metadata, protocols, data links, and reflection across an entire class or research group. |
| **Integrated Feedback** | Instructors and peers can leave dated, line-by-line feedback through **GitHub Issues**, **Commit Comments**, and **Pull Requests**. |
| **Transferable Career Skills** | Students build practical version-control and open-science habits used in academic research, biotechnology, and data science. |

---

## Learning Outcomes & Resource Map

By working through this resource, learners and educators will be able to:

| # | Learning Outcome | Where You Practice It | How It Is Assessed |
| :---: | :--- | :--- | :--- |
| **LO 1** | **Describe** the use of GitHub as a platform for reproducible laboratory documentation. | [Why GitHub as an ELN](#why-use-github-as-an-electronic-lab-notebook), [Student Guidelines](student-guidelines/README.md), [Best Practices](student-guidelines/04-best-practices.md) | Entry metadata, raw-data immutability, transparent error tracking via Issues |
| **LO 2** | **Explain** the importance of a lab notebook *template* and the process of *committing* changes. | [Getting Started](student-guidelines/01-getting-started.md), [Notebook Structure](student-guidelines/02-notebook-structure.md), [Recording Experiments](student-guidelines/03-recording-experiments.md) | Consistent folder layout, meaningful commit messages, timely per-session commits |
| **LO 3** | **Evaluate** templates to determine features and requirements for several different courses, research projects, and use cases. | [Templates & Evaluation Guide](templates/README.md), [Create a Template Repository](instructor-setup/02-template-repository.md) | Template comparison activity and customized course/project template selection |

---

## How the GitHub ELN Workflow Works

```mermaid
flowchart LR
    A["Instructor Template<br/>(Structure & Prompts)"] --> B["Student Notebook Repo<br/>(Private or Forked Copy)"]
    B --> C["Record Experiment<br/>(Edit + Add Raw Data)"]
    C --> D["Commit & Push<br/>(Timestamped Snapshot)"]
    D --> E["Review & Feedback<br/>(Issues, Comments, Rubric)"]
    E -.->|Iterative improvement| C
```

*Text description of the diagram:* An instructor creates a shared template repository containing standard folders and entry prompts. Each student receives or forks their own notebook repository, records experiments and raw data locally (or via the web), commits and pushes timestamped snapshots to GitHub, and receives structured instructor or TA feedback through GitHub Issues, commit comments, and a rubric — creating a continuous loop of reproducible documentation.

---

## 5-Minute Quick Start

> [!TIP]
> **New to GitHub?** You do **not** need to know how to code to use this resource. Every guide includes step-by-step instructions with beginner-friendly visual options (VS Code, GitHub Web Editor, or GitHub Desktop) alongside optional command-line commands.

1. **Choose your role:** Open the [Student Guidelines](student-guidelines/README.md) or the [Instructor Setup Guide](instructor-setup/README.md).
2. **Explore and evaluate templates:** Browse [`templates/`](templates/README.md) and review the [worked example entry](templates/example-experiment-entry.md).
3. **Make your first commit:** Record a sample entry and push your first timestamped snapshot to GitHub.

---

## Student Pathway

Designed for learners starting from scratch — no prior GitHub or programming experience required.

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

A repeatable workflow for planning, provisioning, monitoring, and assessing student ELNs in courses or research groups.

Begin with the **[Instructor Setup Overview](instructor-setup/README.md)**:

| Step | Guide | Est. Time | What You Will Accomplish |
| :---: | :--- | :---: | :--- |
| **1** | [Create a GitHub Organization](instructor-setup/01-create-organization.md) | 10 min | Set up a shared course/lab workspace with privacy-conscious default permissions |
| **2** | [Create a Template Repository](instructor-setup/02-template-repository.md) | 15 min | Build a reusable starter notebook tailored to your course's learning outcomes |
| **3** | [Invite Students & Provision Repos](instructor-setup/03-invite-students.md) | 10–20 min | Onboard students via Web UI, GitHub CLI scripts, GitHub Classroom, or shared forks |
| **4** | [Review and Grade Notebooks](instructor-setup/04-review-notebooks.md) | 15 min | Configure feedback labels, inspect commit history, and grade with an outcomes-aligned rubric |

---

## Templates & Assessment Tools

All templates are customizable and open-licensed so you can adapt them to introductory labs, Course-based Undergraduate Research Experiences (CUREs), independent research, or computational courses.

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
