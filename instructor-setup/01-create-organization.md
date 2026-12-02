[Home](../README.md) / [Instructor Setup](README.md) / **Step 1 — Create a GitHub Organization**

# Step 1 — Create a GitHub Organization *(Optional)*

> **At a Glance**  
> **Estimated Time:** 10 minutes · **Output:** A shared course or lab workspace (`github.com/your-org-name`)  
> **Skip this step if:** Your institution already provides an Enterprise Organization/Team for your course, or you chose the Shared-Repo Fork model.

A **GitHub Organization** acts as a dedicated workspace that houses your template repository and every student's notebook in one organized location.

---

## 1.1 Create the Organization

1. Sign in to GitHub with your instructor account.
2. Select the **`+`** icon in the top-right corner and choose **New organization**.

<img width="2934" height="1600" alt="GitHub top navigation bar showing the plus dropdown menu with New organization highlighted" src="GitHubOrganization.png" />

3. Select the **Free** plan to get started.
4. Enter your organization details:
   - **Organization name:** Use a short, clear identifier (for example, `goller-lab` or `bio360-fall2026`).
   - **Contact email:** Your institutional (`.edu`) email address.
   - **Belongs to:** Choose **My personal account** (unless instructed otherwise by campus IT).
5. Select **Create organization**.

> [!TIP]
> **Unlock Free Private Team Features via GitHub Education:** Verified faculty and instructors receive free **GitHub Team** upgrades for course organizations — including unlimited private repositories and branch protection. Apply at [education.github.com/teachers](https://education.github.com/teachers) at least 1–2 weeks before classes start.

---

## 1.2 Configure Privacy & Default Settings

Immediately after creating your organization, open its **Settings** tab and set privacy-safe defaults:

### Member Privileges (**Settings → Member privileges**)
- **Base permissions:** Set to **No permission**. This ensures students can only view or edit the specific notebook repository you assign to them — protecting peer privacy and academic integrity.
- **Repository creation:** Uncheck **Allow members to create repositories** so students use your provisioned notebooks rather than creating stray repositories.

### Repository Defaults (**Settings → Repository defaults**)
- **Default branch name:** Confirm it is set to `main`.

> [!IMPORTANT]
> **Why `No permission` matters:** By default, GitHub Organizations grant all members Read access to every repository in the organization. Changing Base permissions to **No permission** keeps each student's private notebook visible only to that student, you, and designated TAs/Owners.

---

## 1.3 Add Co-Instructors and Teaching Assistants

You are automatically an **Owner** when you create the organization. To grant co-instructors or TAs full access to review all student notebooks:

1. Go to the **People** tab on your organization page.
2. Select **Invite member**.
3. Enter their GitHub username or email address.
4. Assign the **Owner** role (or create a dedicated `instructors-tas` Team with Maintain/Admin access to student repos).

---

## 1.4 *(Optional)* Organize Cohorts with Teams

**Teams** make it easy to group students by lab section, project group, or semester cohort:

1. Go to the **Teams** tab on your organization page and select **New team**.
2. Name the team clearly (for example, `section-001`, `team-fungi`, or `ug-research-fall2026`).
3. Populate team members after inviting students in [Step 3](03-invite-students.md).

*(If you use a campus-managed GitHub Enterprise environment, email your system administrator with your roster to request a course team and verify your instructor access before Week 1.)*

---

## Verification Checklist

### For a standard GitHub Organization:
- [ ] Organization is accessible at `github.com/your-org-name`.
- [ ] You (and any co-instructors/TAs) appear as **Owners** under **People**.
- [ ] **Base permissions** are set to **No permission**.
- [ ] Default branch name is `main`.

### For an institutional GitHub Enterprise Team:
- [ ] System administrator has provisioned your course repository or team.
- [ ] You verified access to the team and confirmed how students sign in for the first time.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Instructor Setup](README.md) | [Step 1: Create Organization](#step-1--create-a-github-organization-optional) | [Step 2: Create a Template Repository](02-template-repository.md) |
