[Home](../README.md) / [Student Guidelines](README.md) / **1. Getting Started with GitHub**

# 1. Getting Started with GitHub

> **At a Glance**  
> **Estimated Time:** 20–30 minutes · **Prerequisites:** A computer with internet access and your institutional email  
> ** Learning Outcome (LO 2):** Explain how your local lab notebook connects to GitHub and how the *save → stage → commit → push* workflow preserves your scientific record.

---

## How Your Local Notebook Syncs with GitHub

Before clicking any buttons, take 30 seconds to understand the 4-step rhythm you will repeat after every lab session:

```mermaid
flowchart LR
    A["1. Fork<br/>(The class repository)"] --> B["2. Edit<br/>(Files in GitHub)"]
    B --> C["3. Commit<br/>(Timestamped local snapshot<br/>with a message)"]
```

*Text description of the diagram:* Working in a GitHub ELN follows four steps: (1) Fork the class repository; (2) Edit your files in GitHub; and (3) Commit them with a brief descriptive message to create a permanent timestamped snapshot.

> [!IMPORTANT]
> **Commit** your changes after editing your document and files; otherwise, they will not be saved or visible to your instructor. 
---

## Step 1 — Create a GitHub Account

1. Go to [github.com](https://github.com) and select **Sign up**.
2. Choose a professional username that identifies you clearly (for example, `firstname-lastname` or your university username).
3. Use your **institutional email address** — this also qualifies you for the free [GitHub Student Developer Pack](https://education.github.com/pack).
4. Complete the email verification prompt.

---

## Step 2 — Enable Two-Factor Authentication (2FA)

GitHub requires 2FA on most accounts and institutional organizations to protect your research records.

1. Open **Settings → Password and authentication** on GitHub.
2. Under **Two-factor authentication**, select **Enable two-factor authentication**.
3. Follow the prompts using an authenticator app (recommended) or SMS, and save your recovery codes in a safe place.

---

## Step 3 — Get Your Lab Notebook Repository

### Fork a Shared Course Repository

1. Open the main course repository shared by your instructor.
2. In the upper-right corner of the repository page, select **Fork**.

<img width="1306" height="743" alt="GitHub repository header showing the Fork button highlighted in the upper-right corner" src="https://github.com/user-attachments/assets/286449e8-83ee-41e0-8b08-c9881a53c68e" />

3. Under **Owner**, select your personal GitHub username. Under **Repository name**, follow your course's naming format (for example, `coursecode-your-name`, such as `mb360-alex-rivera`).

<img width="796" height="499" alt="GitHub Create a new fork form showing the Owner dropdown menu and Repository name text field" src="https://github.com/user-attachments/assets/07feb178-7cc2-44bc-9140-df5dfc860621" />

4. Select **Create fork**. You now have your own linked copy of the notebook where you can commit changes and pull future updates from your instructor.

---

## Step 4 — Keep Your Notebook Synced

If your instructor adds new lab templates or announcements to the main course repository, you will need to update your forked repository:

1. Open **your forked repository** on GitHub.
2. Select **Sync fork** → **Update branch** to pull instructor updates into your GitHub copy.

<img width="1206" height="710" alt="GitHub forked repository page showing the Sync fork dropdown button above the file list" src="https://github.com/user-attachments/assets/27aa58cb-a167-4dfc-8614-42def7378c6f" />

---

## Step 5 — Share Access & Submit Entries *(Course-Specific)*

- **Since you created a fork of the main repository, you'll have to share access with your instructors:**
  1. Open your repository on GitHub and go to **Settings → Collaborators**.
  2. Select **Add people** and add your instructor and teaching assistant(s). You can find them by typing their names in the search bar.
  3. Set the permission level to  **Write/Editor**. If GitHub doesn't allow you to do this, add the instructors and TA as viewers and then change to Write/Editor.
- **Submitting an entry in your LMS (e.g., Moodle, Canvas, Blackboard):** Open the specific lab entry `.md` file on GitHub, copy its full web URL from your browser's address bar, and paste that link into your course assignment submission.

---

## Verification Checklist

Before moving on, confirm you have completed every step:

- [ ] GitHub account created with 2FA enabled.
- [ ] Personal notebook repository exists on GitHub (via Organization or Fork).
- [ ] Edit your forked lab notebook
- [ ] Commit changes from these edits so they are visible to the instructors
- [ ] Allow your instructors to access your repo

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Student Guidelines](README.md) | [1. Getting Started](#1-getting-started-with-github) | [2. Structuring Your Lab Notebook](02-notebook-structure.md) |
