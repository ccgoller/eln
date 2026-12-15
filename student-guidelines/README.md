[Home](../README.md) / **Student Guidelines**

# Student Guidelines — Electronic Lab Notebooks (ELNs) on GitHub

Welcome! This guide walks you through setting up and maintaining an **Electronic Lab Notebook (ELN)** on GitHub — even if you have never used Git, GitHub, or Markdown before.

> [!NOTE]
> ** Learning Outcomes:** By completing this pathway, you will be able to:
> - **Describe** how GitHub supports reproducible laboratory documentation (**LO 1**).
> - **Explain** why templates matter and how the *save → stage → commit → push* workflow creates a timestamped scientific record (**LO 2**).
> - **Evaluate** notebook templates for your course or research needs (**LO 3**).

---

## Learning Path

Follow these guides in order during your first week of lab:

| Step | Guide | Est. Time | Summary |
| :---: | :--- | :---: | :--- |
| **1** | [Getting Started with GitHub](01-getting-started.md) | 20–30 min | Create an account, get your notebook repository, install tools, and make your first commit |
| **1b** | [SSH Key Setup *(Troubleshooting)*](01b-ssh-setup.md) | 10 min | Only needed if enterprise or HTTPS login blocks cloning or pushing |
| **2** | [Structuring Your Lab Notebook](02-notebook-structure.md) | 10 min | Understand the folder layout, ISO file-naming conventions, and your notebook `README.md` |
| **3** | [Recording Experiments](03-recording-experiments.md) | 15 min | Write thorough entries, use scientific Markdown, add data/images, and write clear commit messages |
| **4** | [Best Practices](04-best-practices.md) | 10 min | Keep raw data intact, track corrections with Issues, and make entries accessible & reproducible |
| **+** | [Templates & Worked Example](../templates/README.md) | 10 min | Browse ready-to-use templates, evaluate template features, and view a completed sample entry |
| **?** | [Frequently Asked Questions](../FAQ.md) | As needed | Quick fixes for common Git, VS Code, authentication, and formatting errors |

---

## Choose Your Editing Tool

Every lab notebook on GitHub is just a folder of plain-text Markdown (`.md`) files and data files. You can edit your notebook using whichever tool your course recommends:

| Tool | Best For | Pros |
| :--- | :--- | :--- |
| **VS Code** *(Recommended in guides)* | Most students working on a laptop | Side-by-side Markdown preview, visual Source Control panel, easy file drag-and-drop |
| **GitHub Desktop** | Visual Git without terminal commands | Simple point-and-click committing, syncing, and history browsing |
| **GitHub Web Editor** *(Recommended for ease of use)*| Quick edits or Chromebook/tablet users | Zero installation required; click the pencil icon on any file on GitHub |
| **Command Line (Terminal)** | Students comfortable with shell commands | Fast, scriptable, works identically across Linux, macOS, and Windows Git Bash |

---

## Quick Reference Card

| Task | In VS Code | In the Terminal (Command Line) |
| :--- | :--- | :--- |
| **Start a new experiment entry** | Copy `templates/experiment-entry.md` into `experiments/` and rename | `cp templates/experiment-entry.md experiments/YYYY-MM-DD_title.md` |
| **Save local changes** | `Cmd + S` (macOS) or `Ctrl + S` (Windows/Linux) | Save in your text editor |
| **Stage, commit & push work** | Source Control panel → click **+** → write message → **Commit & Push** | `git add . && git commit -m "Describe change" && git push` |
| **Pull instructor updates** | Source Control panel → click **Sync Changes** | `git pull` |
| **Add a raw data file** | Drag the file into your local `data/` folder, then commit & push | Copy file into `data/`, then `git add data/ && git commit && git push` |
| **Write a weekly summary** | Copy `templates/weekly-summary.md` into `summaries/` | `cp templates/weekly-summary.md summaries/YYYY-WXX_weekly.md` |
| **Ask a question / log an error** | Open a **GitHub Issue** in your repository and `@mention` your instructor | Open an Issue on your repository's GitHub page |

---

## Need Help?

- Search the **[FAQ](../FAQ.md)** for error messages and troubleshooting steps.
- Look at the **[Worked Example Experiment Entry](../templates/example-experiment-entry.md)** if you are unsure how much detail to write.
- Open a **GitHub Issue** in your notebook repository and tag your instructor or TA.
- Bring your laptop to lab or office/student hours.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Main README](../README.md) | [Student Guidelines](#student-guidelines--electronic-lab-notebooks-elns-on-github) | [1. Getting Started with GitHub](01-getting-started.md) |
