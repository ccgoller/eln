[Home](../README.md) / [Instructor Setup](README.md) / **Step 3 — Invite Students & Provision Notebooks**

# Step 3 — Invite Students & Provision Notebooks

> **At a Glance**  
> **Estimated Time:** 10–20 minutes · **Output:** Every student has their own notebook repository with push access  
> **Prerequisites:** Your `notebook-template` repository from [Step 2](02-template-repository.md)

Choose the provisioning workflow below that matches the deployment model you selected in the [Instructor Setup Overview](README.md#choose-your-deployment-model).

---

## 3.1 Collect Student GitHub Usernames

Before inviting students to an Organization, gather their GitHub usernames during Week 1 via:

- A short LMS quiz/survey or Google Form asking for **Full Name**, **Institutional Email**, and **GitHub Username**.
- A 10-minute onboarding activity in the first lab session.

> [!TIP]
> Share **[Student Guidelines — Getting Started](../student-guidelines/01-getting-started.md)** in advance so students create their GitHub account and enable 2FA before class.

---

## 3.2 Provision Repositories — Choose Your Method

### Method A: GitHub Organization — Web Interface *(Best for < 15 Students)*

1. **Invite each student:** Go to your organization → **People** → **Invite member**, enter their GitHub username or email, set role to **Member** *(not Owner)*, and select **Send invitation**.
2. **Create each student's notebook:**
   - Go to your organization → **New repository**.
   - Under **Repository template**, select `notebook-template`.
   - Name the repository `notebook-firstname-lastname` (lowercase with hyphens).
   - Set visibility to **Private** and select **Create repository**.
3. **Grant the student write access:** Open the new repository → **Settings → Collaborators and teams → Add people**, select the student, and assign **Write** access.

---

### Method B: GitHub Organization — Automated CLI Script *(Best for 15–100+ Students)*

Install the [GitHub CLI (`gh`)](https://cli.github.com/) and run `gh auth login` once.

#### 1. Bulk-invite students to the Organization

Save GitHub usernames in a plain text file (`students.txt`, one username per line) and run:

```bash
ORG="your-org"

while IFS= read -r username; do
  [ -z "$username" ] && continue
  gh api \
    --method PUT \
    -H "Accept: application/vnd.github+json" \
    "/orgs/$ORG/memberships/$username" \
    -f role=member
  echo "Invited $username"
done < students.txt
```

#### 2. Bulk-create private notebook repositories from your template

Save student names and usernames in a CSV file (`students.csv`):

```csv
firstname,lastname,github_username
Jane,Smith,janesmith
John,Doe,johndoe
```

Run this macOS- and Linux-compatible script:

```bash
#!/usr/bin/env bash
set -euo pipefail

ORG="your-org"
TEMPLATE="notebook-template"

tail -n +2 students.csv | while IFS=',' read -r first last username; do
  # Portable lowercase conversion (works on macOS Bash 3.2 and Linux Bash 4+)
  first_lc=$(printf '%s' "$first" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9-')
  last_lc=$(printf '%s' "$last" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9-')
  REPO="notebook-${first_lc}-${last_lc}"

  # Create private repo from template
  gh repo create "$ORG/$REPO" \
    --template "$ORG/$TEMPLATE" \
    --private

  # Grant the student write (push) access
  gh api \
    --method PUT \
    -H "Accept: application/vnd.github+json" \
    "/repos/$ORG/$REPO/collaborators/$username" \
    -f permission=push

  echo "Created $ORG/$REPO and granted push access to $username"
done
```

> [!NOTE]
> **Permission levels:** `push` (Write) lets students commit, push, and open issues without allowing them to delete the repository or alter branch protection settings.

---

### Method C: GitHub Classroom *(Best for Large Enrollment Courses)*

If you prefer zero manual inviting:

1. Sign in to [classroom.github.com](https://classroom.github.com/) and link your GitHub Organization.
2. Create a **New assignment** (Individual), select your `notebook-template` repository as the starter code, and choose **Private** repositories.
3. Share the generated **invitation link** in your LMS. When each student clicks the link, GitHub Classroom automatically creates their private notebook repository and connects it to your roster.

---

### Method D: Shared Course Repository *(Student Fork Workflow)*

If you are not using a GitHub Organization:

1. Share the URL of your main course notebook repository with students.
2. Direct students to follow **[Option B — Fork a Shared Course Repository](../student-guidelines/01-getting-started.md#option-b--fork-a-shared-course-repository)** and **[Step 10 — Share Access & Submit Entries](../student-guidelines/01-getting-started.md#step-10--share-access--submit-entries-course-specific)** to add you and your TAs as collaborators and submit entry URLs via your LMS.

---

## 3.3 *(Optional)* Add Students to Organization Teams

If you created section or project Teams in [Step 1](01-create-organization.md#14-optional-organize-cohorts-with-teams), add students via **Teams → [Team Name] → Add a member**, or automate with:

```bash
gh api \
  --method PUT \
  -H "Accept: application/vnd.github+json" \
  "/orgs/your-org/teams/your-team/memberships/student-username" \
  -f role=member
```

---

## 3.4 Send Students Their Launch Message

Share each student's repository URL (`https://github.com/your-org/notebook-firstname-lastname`) with a clear Week 1 action list:

1. Accept the GitHub Organization invitation (expires after **7 days** — check spam or [github.com/notifications](https://github.com/notifications)).
2. Clone the repository following **[Getting Started — Step 6](../student-guidelines/01-getting-started.md#step-6--clone-your-notebook-repository-to-your-computer)**.
3. Complete a low-stakes **"Hello Lab" first commit** updating their `README.md` before Lab 2.

---

## Verification Checklist

- [ ] Every student has accepted their organization invitation (or forked the course repo).
- [ ] Every student has a properly named repository with `push` (Write) access.
- [ ] All students have successfully completed their first test commit and push (verified during Week 1!).

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Step 2: Template Repository](02-template-repository.md) | [Step 3: Invite Students](#step-3--invite-students--provision-notebooks) | [Step 4: Review and Grade Notebooks](04-review-notebooks.md) |
