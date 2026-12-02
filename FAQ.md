[Home](README.md) / **Frequently Asked Questions**

# Frequently Asked Questions (FAQ)

Quick answers and step-by-step troubleshooting for students, teaching assistants, and instructors using a GitHub-based Electronic Lab Notebook (ELN).

---

## Contents

- [General](#general)
- [GitHub Account and Access](#github-account-and-access)
- [Git Setup and Authentication](#git-setup-and-authentication)
- [VS Code, Committing, Pushing, and Syncing](#vs-code-committing-pushing-and-syncing)
- [Files, Images, and Data](#files-images-and-data)
- [Markdown and Formatting](#markdown-and-formatting)
- [Instructor Questions](#instructor-questions)

---

## General

### What is a GitHub-based ELN?

An Electronic Lab Notebook (ELN) built on GitHub stores your experimental records as plain-text Markdown files alongside raw data in a Git repository. Every change is tracked with an author and timestamp, making your notebook version-controlled, searchable, portable, and auditable.

### Do I need to know how to code?

**No.** You only need basic Markdown formatting and the 4-step workflow (*save → stage → commit → push*). You can perform every step visually in VS Code or GitHub Desktop — no programming required. Start with [Student Guidelines — Getting Started](student-guidelines/01-getting-started.md).

### Can I use GitHub Desktop instead of VS Code or the command line?

Yes. [GitHub Desktop](https://desktop.github.com/) provides a clean graphical interface for cloning, committing, syncing, and viewing history. Every step in our written guides has a direct GitHub Desktop equivalent.

### Can I use the GitHub web editor instead of cloning the repository?

For quick text edits (or if you are using a Chromebook/tablet), yes — click the **pencil icon** on any Markdown file on GitHub to edit and commit directly in your browser. For adding multiple data files, renaming files, or working offline, cloning with VS Code is much smoother.

---

## GitHub Account and Access

### I didn't receive the organization invitation email.

1. Check your spam, junk, or promotions folder.
2. Sign in to [github.com/notifications](https://github.com/notifications) or visit the organization URL directly — pending invitations appear as a banner at the top of the page.
3. Invitations expire after **7 days**. If yours expired, ask your instructor to resend it.

### I accepted the invitation, but I can't see my notebook repository.

- Confirm you are signed in to the same GitHub account you gave your instructor.
- Open the organization page shared by your instructor and select **Repositories**.
- If your repository is still missing, notify your instructor — it may not have been created or assigned to your username yet.

### My new GitHub account was flagged or restricted.

Brand-new accounts occasionally trigger GitHub's automated anti-spam filters. Submit a short ticket at [support.github.com](https://support.github.com) using your institutional (`.edu`) email explaining that you are a university student setting up a course lab notebook. Support typically resolves this quickly.

---

## Git Setup and Authentication

### `git` is not recognized after installation (Windows).

Close and reopen PowerShell, Command Prompt, Git Bash, or VS Code after installing Git so your system reloads `PATH`. If the issue continues, reinstall Git from [git-scm.com/download/win](https://git-scm.com/download/win) and verify *"Git from the command line and also from 3rd-party software"* is checked.

### `git push` or `git clone` fails with a password or Enterprise login error.

GitHub no longer accepts account passwords for Git command-line operations, and institutional GitHub Enterprise setups sometimes block HTTPS login prompts. You have two reliable options:

- **Option A — SSH Key *(Recommended for Enterprise / repeated issues)*:** Follow our step-by-step **[SSH Key Setup Guide](student-guidelines/01b-ssh-setup.md)**.
- **Option B — Personal Access Token (PAT):**
  1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**.
  2. Select **Generate new token**, grant the `repo` scope, and choose an expiration date (e.g., end of semester).
  3. Copy the token and paste it when Git prompts for a password.

### Git asks for my credentials on every push.

Enable Git's credential helper once:

```bash
# macOS — store in Apple Keychain
git config --global credential.helper osxkeychain

# Windows — use Windows Credential Manager
git config --global credential.helper manager

# Linux — cache credentials in memory for 1 hour (safer than plaintext store)
git config --global credential.helper 'cache --timeout=3600'
```

### I get `"Please tell me who you are"` when committing.

Set your global Git identity using the **same email** linked to your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.edu"
```

### My commits show the wrong name or email.

Update your global config above. To fix the author on your **most recent unpushed commit**:

```bash
git commit --amend --reset-author --no-edit
```

> [!WARNING]
> Do not amend commits that have already been pushed — rewriting shared history causes sync errors.

---

## VS Code, Committing, Pushing, and Syncing

### I saved my file in VS Code, but my changes aren't showing on GitHub!

Saving (`Cmd + S` / `Ctrl + S`) only saves to your local computer. To send your work to GitHub:

1. Open the **Source Control** icon (branching tree) on the left sidebar of VS Code.
2. Click **`+`** next to your edited file(s) to **Stage** them.
3. Type a short commit message and choose **Commit & Push** (or run `git push` in the terminal).

### `git push` fails with `"rejected — non-fast-forward"`.

GitHub has newer commits than your local computer (for example, you edited a file in the GitHub web editor or synced your fork). Pull first, then push:

```bash
git pull --rebase
git push
```

### I committed to the wrong branch.

If the commit has **not yet been pushed**, move it cleanly:

```bash
# Create the correct branch containing your commit
git checkout -b correct-branch-name

# Switch back and undo the last commit on the wrong branch
git checkout wrong-branch-name
git reset --hard HEAD~1
```

### I accidentally committed a file that is too large (> 100 MB) and push fails.

If the commit has **not yet been pushed**:

```bash
git rm --cached path/to/largefile
echo "path/to/largefile" >> .gitignore
git add .gitignore
git commit --amend --no-edit
```

For large scientific datasets (> 50 MB), ask your instructor about [Git LFS](https://git-lfs.com/) or external institutional storage.

---

## Files, Images, and Data

### What is the maximum file size I can commit?

GitHub warns for files over **50 MB** and blocks files over **100 MB**. Keep raw tabular data (`.csv`, `.tsv`) and compressed figures (`.png`, `.jpg`, `.svg`) in `data/`, and use [Git LFS](https://git-lfs.com/) or an institutional repository (linking the DOI/path in your entry) for huge imaging or sequencing files.

### My image isn't displaying in Markdown on GitHub.

Check these three common causes:
1. **Relative path & case sensitivity:** `../data/2026-09-14_gel.png` must match the exact capitalization of both the folder (`data/` vs `Data/`) and filename.
2. **File not pushed:** Make sure the image file itself was staged, committed, and pushed — local files on your hard drive cannot render on GitHub.
3. **Supported format:** Use `.png`, `.jpg`, `.gif`, `.svg`, or `.webp` (note that `.tif` / `.tiff` files do not render inline in most web browsers — keep the `.tif` as raw data and save a `.png` copy for inline display).

```markdown
<!-- Correct relative path from experiments/ to data/ with descriptive alt text -->
![1% agarose gel showing 1,500 bp band in Lane 3](../data/2026-09-14_gel-image.png)
```

### Can I store sensitive or regulated data (patient records, human subjects, unpublished proprietary sequences)?

**No — stop and check institutional policy first.** Never commit regulated, personally identifiable, or HIPAA/FERPA-protected data to a public repository. Even in a private GitHub repository, verify with your instructor and institution's data governance office whether GitHub is approved for that data classification.

### How do I remove a file I accidentally committed?

- **If not yet pushed:**
  ```bash
  git rm --cached sensitive-file.txt
  echo "sensitive-file.txt" >> .gitignore
  git add .gitignore
  git commit --amend --no-edit
  ```
- **If already pushed:** Contact your instructor immediately and follow [GitHub's guide on removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

---

## Markdown and Formatting

### My Markdown table isn't rendering properly.

Tables require a header row, a separator row of dashes (`---`) with one column per header, and no blank lines inside the table:

```markdown
| Sample | OD600 | Notes |
| :--- | :---: | :--- |
| Control | 0.01 | Blank media |
| Isolate B4 | 0.64 | Exponential phase |
```

### How do I add checkboxes (task lists)?

```markdown
- [ ] Unchecked next step
- [x] Completed step
```

### How do I write subscripts, superscripts, or code blocks?

- **Subscripts & superscripts:** `H<sub>2</sub>O` → H<sub>2</sub>O · `10<sup>6</sup>` → 10<sup>6</sup>
- **Fenced code blocks:** Wrap commands or code in triple backticks with a language name:

````markdown
```bash
git status
```
````

### My headings aren't showing up in GitHub's Table of Contents.

Always put a space after `#` (`## Results`, not `##Results`), and make sure headings are not inside a fenced code block.

---

## Instructor Questions

### How many students can I add to a free GitHub Organization?

GitHub Free Organizations support unlimited members and public repositories. To unlock **GitHub Team** features (such as private student repositories with branch protection and unlimited collaborators) at no cost, verify your educator status at [education.github.com/teachers](https://education.github.com/teachers).

### A student cannot see their repository.

1. Confirm the student accepted the organization invitation (check **People → Pending invitations**).
2. Open the student's repository → **Settings → Collaborators and teams** and confirm the student has **Write** (`push`) access.
3. If using Teams, confirm the student was added to the correct team and the team is linked to the repository.

### How do I leave feedback on student notebooks?

- **GitHub Issues** *(best for weekly checkpoints & rubrics)* — persistent, labeled, and assignable.
- **Inline Commit Comments** *(best for specific line-level edits)* — click any commit and select `+` next to a line.
- **Pull Request Reviews** *(best for formal sign-off workflows)* — requires branch protection on `main`.

See [Step 4 — Review and Grade Notebooks](instructor-setup/04-review-notebooks.md) and our [ELN Assessment Rubric](templates/rubric.md).

### Can I prevent students from rewriting commit history?

Yes — enable a branch protection rule on `main` (**Settings → Branches → Add branch protection rule**) and leave **Allow force pushes** disabled. This blocks `git push --force` while still letting you choose whether to require Pull Requests.

### How do I bulk-create notebook repositories for a full class?

Use [GitHub Classroom](https://classroom.github.com/) or the GitHub CLI (`gh`):

```bash
ORG="your-org"
TEMPLATE="notebook-template"

while IFS= read -r username; do
  [ -z "$username" ] && continue
  gh repo create "$ORG/notebook-$username" \
    --template "$ORG/$TEMPLATE" \
    --private

  gh api --method PUT \
    -H "Accept: application/vnd.github+json" \
    "/repos/$ORG/notebook-$username/collaborators/$username" \
    -f permission=push
done < students.txt
```

See [Step 3 — Invite Students & Provision Notebooks](instructor-setup/03-invite-students.md) for the complete CSV-based workflow.

---

## Still Stuck?

- Review the [Student Guidelines](student-guidelines/README.md) or [Instructor Setup Guide](instructor-setup/README.md).
- Open a **GitHub Issue** in your notebook repository and tag your instructor or TA.
- Consult [GitHub Docs](https://docs.github.com) or attend lab office hours.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Main README](README.md) | [FAQ](#frequently-asked-questions-faq) | [Accessibility Guidelines](ACCESSIBILITY.md) |
