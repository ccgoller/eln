[Home](../README.md) / [Instructor Setup](README.md) / **Step 4 — Review and Grade Notebooks**

# Step 4 — Review and Grade Notebooks

> **At a Glance**  
> **Estimated Time:** 15 minutes to configure · **Tools:** GitHub Web UI, Issue Labels, and the [ELN Assessment Rubric](../templates/rubric.md)  
> **Aligned Outcomes (LO 1, LO 2 & LO 3):** Monitor reproducible documentation habits, provide timely formative feedback, and assess notebooks transparently.

---

## 4.1 Run a Low-Stakes Week 1 Check-In *(Highly Recommended)*

The single most effective way to prevent mid-semester technical panic is a **5-minute Week 1 check-in**:

- Verify every student has pushed at least one commit (e.g., updating their `README.md` or completing the [Template Evaluation Activity](../templates/README.md#classroom-activity-evaluate--customize-a-template)).
- Catch SSH/HTTPS authentication errors early (direct affected students to [1b. SSH Key Setup](../student-guidelines/01b-ssh-setup.md)).
- Leave one encouraging **GitHub Issue** or commit comment so students experience receiving feedback on GitHub.

---

## 4.2 *(Optional)* Protect the `main` Branch

For courses requiring formal sign-off before entries become part of the official record, enable branch protection on `main`:

1. Open a student repository → **Settings → Branches → Add branch protection rule**.
2. Set **Branch name pattern** to `main`.
3. Enable **Require a pull request before merging** (Required approvals: `1`) and leave **Allow force pushes** disabled (which prevents rewriting commit history).
4. Select **Create** (or **Save changes**).

> [!NOTE]
> **Trade-off:** Pull-request workflows teach formal peer/mentor review and create a strong audit trail, but add extra steps for beginners. For introductory courses, you can skip required PRs and still disable force-pushes, reviewing commits directly on `main`.

---

## 4.3 Standardize Feedback with Issue Labels

Consistent labels help students immediately see what requires action without relying on color alone:

| Label | Hex Color | Meaning & When to Use |
| :--- | :---: | :--- |
| `feedback` | `#0075ca` | General constructive instructor or TA comments |
| `missing-entry` | `#e4e669` | Expected lab session entry has not yet been committed |
| `needs-revision` | `#d93f0b` | Entry requires scientific detail, data linkage, or formatting fixes |
| `approved` | `#0e8a16` | Checkpoint reviewed and meets rubric expectations |
| `question` | `#cc317c` | Student question awaiting instructor/TA reply |

Automate label setup for a repository with the GitHub CLI (`--force` updates existing labels safely):

```bash
#!/usr/bin/env bash
ORG="your-org"
REPO="notebook-student-name"

gh label create "feedback"       --color "0075ca" --description "General instructor feedback" --force --repo "$ORG/$REPO"
gh label create "missing-entry"  --color "e4e669" --description "Missing scheduled lab entry" --force --repo "$ORG/$REPO"
gh label create "needs-revision" --color "d93f0b" --description "Needs additional detail or revision" --force --repo "$ORG/$REPO"
gh label create "approved"       --color "0e8a16" --description "Checkpoint reviewed and approved" --force --repo "$ORG/$REPO"
gh label create "question"       --color "cc317c" --description "Student question for instructor/TA" --force --repo "$ORG/$REPO"
```

---

## 4.4 Weekly Review Workflows

### Option 1: Inspect Commit History (Fastest Weekly Scan)
1. Open the student's repository and select **Commits** (clock icon above the file list).
2. Check commits made since your last review for:
   - Regular, timely commits near each lab session.
   - Descriptive commit messages (not just `"update"`).
   - Raw data files added to `data/` alongside Markdown entries.
   - Updated `README.md`.

### Option 2: Leave Inline Comments on Specific Lines
1. Open any commit from the **Commits** list.
2. Hover over a line in the diff and select the blue **`+`** icon.
3. Write a concise comment (for example, *"Please add the lot number for your master mix"*) and select **Add single comment**. GitHub emails the student automatically.

### Option 3: Leave Checkpoint Feedback via GitHub Issues
1. Open the repository's **Issues** tab → **New issue**.
2. Paste the [Quick Feedback Snippet](../templates/rubric.md#quick-feedback-snippet-copy-paste-into-a-github-issue), apply a label (`feedback`, `needs-revision`, or `approved`), and **Assign** the issue to the student.

---

## 4.5 Assessing Notebooks with an Outcomes-Aligned Rubric

Use our ready-to-adopt **[4-Level ELN Assessment Rubric](../templates/rubric.md)**, which maps directly to all three course Learning Outcomes:

| Criterion | Aligned Outcome | What to Evaluate |
| :--- | :---: | :--- |
| **Completeness & Timeliness** | LO 1, LO 2 | Every session documented; commits made near lab dates; `README.md` current |
| **Reproducible Scientific Detail** | LO 1 | Reagents, lot numbers, instrument settings, and protocol deviations recorded |
| **Data Integrity & Organization** | LO 1, LO 2 | Raw data preserved untouched in `data/`; consistent ISO naming and valid links |
| **Scientific Reflection** | LO 1 | Clear separation of observations, results, interpretation, and next steps |
| **Version Control & Audit Trail** | LO 2 | Frequent, meaningful commits; transparent error correction via Issues |
| **Accessibility & Communication** | LO 1, LO 3 | Proper heading levels, Markdown tables (no data screenshots), descriptive alt text |
| **Template Evaluation *(Optional)*** | LO 3 | Thoughtful assessment and adaptation of template features for the use case |

### Verifying Commit Timestamps via Command Line

```bash
git clone https://github.com/your-org/notebook-student-name.git
cd notebook-student-name
git log --pretty=format:"%h %ad %an — %s" --date=short
```

### Bulk-Download All Student Notebooks for Offline Review

```bash
#!/usr/bin/env bash
ORG="your-org"

mkdir -p student-notebooks
cd student-notebooks

gh repo list "$ORG" --limit 200 --json name \
  --jq '.[] | select(.name | startswith("notebook-")) | .name' \
| while read -r repo; do
    if [ -d "$repo" ]; then
      echo "Pulling $repo..."
      git -C "$repo" pull --ff-only
    else
      echo "Cloning $repo..."
      gh repo clone "$ORG/$repo"
    fi
  done
```

---

## 4.6 End-of-Term Checklist & Archiving

- [ ] All student repositories reviewed using the [ELN Assessment Rubric](../templates/rubric.md).
- [ ] Feedback Issues resolved or closed, and final scores recorded in your LMS.
- [ ] Decide whether students retain copies (e.g., for portfolios/resumes) and archive course repositories as read-only records.

### Archiving Repositories (Read-Only Preservation)

Archiving preserves every entry, data file, and commit timestamp permanently without allowing further edits:

- **Single repo (Web UI):** **Settings → General → Danger Zone → Archive this repository**.
- **All student repos (GitHub CLI):**

```bash
ORG="your-org"

gh repo list "$ORG" --limit 200 --json name \
  --jq '.[] | select(.name | startswith("notebook-")) | .name' \
| while read -r repo; do
    gh api \
      --method PATCH \
      -H "Accept: application/vnd.github+json" \
      "/repos/$ORG/$repo" \
      -f archived=true
    echo "Archived $ORG/$repo"
  done
```

---

## You're All Set!

Your GitHub ELN system is ready for students. Share the **[Student Guidelines](../student-guidelines/README.md)** and **[ELN Assessment Rubric](../templates/rubric.md)** on Day 1 of your course!

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Step 3: Invite Students](03-invite-students.md) | [Step 4: Review & Grade](#step-4--review-and-grade-notebooks) | [ELN Assessment Rubric](../templates/rubric.md) |
