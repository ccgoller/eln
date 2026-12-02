[Home](../README.md) / **Instructor Setup Guide**

# Instructor Setup Guide — Electronic Lab Notebooks on GitHub

This guide provides a repeatable, low-friction workflow for launching, monitoring, and grading GitHub-based Electronic Lab Notebooks (ELNs) in undergraduate lab courses, CUREs, or research groups.

> [!NOTE]
> **Pedagogical Alignment:** Setting up a structured template repository and weekly review cycle directly supports student mastery of all three repository Learning Outcomes (**LO 1** Reproducible Documentation, **LO 2** Templates & Committing, and **LO 3** Evaluating Templates).

---

## Term-at-a-Glance Lifecycle

```mermaid
flowchart LR
    A["2 Weeks Before<br/>Choose Model &<br/>Create Org"] --> B["1 Week Before<br/>Customize Template<br/>& Rubric"]
    B --> C["Week 1<br/>Provision Repos &<br/>Low-Stakes Check-In"]
    C --> D["Weekly<br/>Review Commits &<br/>Leave Issue Feedback"]
    D --> E["End of Term<br/>Grade with Rubric<br/>& Archive Repos"]
```

*Text description of the diagram:* Two weeks before term, select your deployment model and create a GitHub Organization if needed. One week before term, customize your template repository and assessment rubric. During Week 1, provision student notebooks and run a quick first-commit check-in. Throughout the semester, review commits and leave feedback via GitHub Issues. At the end of the term, score notebooks using your rubric and archive repositories as read-only records.

---

## Step-by-Step Setup Path

| Step | Guide | Est. Time | Output |
| :---: | :--- | :---: | :--- |
| **1** | [Create a GitHub Organization](01-create-organization.md) *(optional)* | 10 min | Shared workspace (`github.com/your-course-org`) with privacy defaults |
| **2** | [Create a Template Repository](02-template-repository.md) | 15 min | `notebook-template` tailored to your course outcomes |
| **3** | [Invite Students & Provision Notebooks](03-invite-students.md) | 10–20 min | One notebook repository per student (via Web UI, CLI, Classroom, or Fork) |
| **4** | [Review and Grade Notebooks](04-review-notebooks.md) | 15 min | Issue labels, review cadence, and outcomes-aligned rubric |

---

## Choose Your Deployment Model

Pick the approach that best matches your class size, privacy requirements, and comfort with GitHub administration:

| Model | Best For | Student Privacy | Setup Effort | Notes |
| :--- | :--- | :--- | :---: | :--- |
| **1. GitHub Organization + Template Repo** *(Recommended)* | Research labs & small-to-medium courses (5–60 students) | Private repos inside your Org (free with [GitHub Education](https://education.github.com/teachers)) | Moderate | Full instructor control, bulk `gh` CLI scripts, easy archiving |
| **2. GitHub Classroom** | Large enrollment courses (30–300+ students) | Automatic private repos per student via single invite link | Low–Moderate | Automates repo creation from your template; integrates with rosters |
| **3. Shared Course Repo (Student Forks)** | Quick-start courses without Org admin overhead | Depends on repo visibility (forks of public repos are public) | Low | Students fork one main repo and add instructors as collaborators; pairs with LMS URL submissions |

> [!WARNING]
> **Student Privacy & FERPA Reminder:** If student notebooks contain graded reflections or identifiable coursework, use **Private repositories** (Model 1 or Model 2) or follow your institution's open-pedagogy consent guidelines before having students publish publicly.

---

## Prerequisites

Before starting, plan for **30–60 minutes** and gather:

- [ ] Your instructor GitHub account ([github.com](https://github.com)).
- [ ] Optional but strongly recommended: Apply for free educator benefits through [GitHub Education](https://education.github.com/teachers) (takes a few days for verification — apply early!).
- [ ] A plan to collect student GitHub usernames during Week 1 (e.g., an intake survey in your LMS or Google Form).
- [ ] Your selected template features — review the **[Templates & Evaluation Guide](../templates/README.md)** and **[ELN Assessment Rubric](../templates/rubric.md)**.

---

## Need Help?

- Check the **[Instructor Questions section of the FAQ](../FAQ.md#instructor-questions)**.
- Open an Issue in this repository to suggest improvements or ask questions.
- Consult [GitHub Docs](https://docs.github.com) or [GitHub Classroom Docs](https://docs.github.com/en/education/manage-coursework-with-github-classroom).

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Main README](../README.md) | [Instructor Setup Guide](#instructor-setup-guide--electronic-lab-notebooks-on-github) | [Step 1: Create a GitHub Organization](01-create-organization.md) |
