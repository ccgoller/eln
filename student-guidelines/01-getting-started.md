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
    A["1. Edit & Save<br/>(On your computer)"] --> B["2. Stage (+)<br/>(Pick files to record)"]
    B --> C["3. Commit<br/>(Timestamped local snapshot<br/>with a message)"]
    C --> D["4. Push<br/>(Upload snapshot<br/>to GitHub)"]
```

*Text description of the diagram:* Working in a GitHub ELN follows four steps: (1) Edit and save your Markdown entry locally on your computer; (2) Stage the modified or newly added files you want to include; (3) Commit them with a brief descriptive message to create a permanent timestamped snapshot; and (4) Push the commit so it is backed up on GitHub and visible to your instructor.

> [!IMPORTANT]
> **Saving is not the same as pushing!** Pressing `Cmd + S` / `Ctrl + S` only saves to your computer. Your instructor can only see your work after you **Stage**, **Commit**, and **Push** to GitHub.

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

Courses set up student notebooks in one of **two ways**. Check your syllabus or ask your instructor which option your course uses:

### Option A — Instructor-Provisioned Repository (GitHub Organization or GitHub Classroom)

*Use this option if your instructor invited you to a GitHub Organization or shared a GitHub Classroom link.*

1. Check your email (or visit [github.com/notifications](https://github.com/notifications)) for an invitation to join your course's GitHub Organization and select **Join**.
2. Open the organization page shared by your instructor (for example, `github.com/your-course-org`).
3. Locate your personal notebook repository (commonly named `notebook-your-name`). If you do not see it, notify your instructor.
4. Proceed directly to **Step 4**.

### Option B — Fork a Shared Course Repository

*Use this option if your instructor shares one main course repository and asks every student to create their own **fork** (personal linked copy).*

1. Open the main course repository shared by your instructor.
2. In the upper-right corner of the repository page, select **Fork**.

<img width="1306" height="743" alt="GitHub repository header showing the Fork button highlighted in the upper-right corner" src="https://github.com/user-attachments/assets/286449e8-83ee-41e0-8b08-c9881a53c68e" />

3. Under **Owner**, select your personal GitHub username. Under **Repository name**, follow your course's naming format (for example, `coursecode-your-name`, such as `mb360-alex-rivera`).

<img width="796" height="499" alt="GitHub Create a new fork form showing the Owner dropdown menu and Repository name text field" src="https://github.com/user-attachments/assets/07feb178-7cc2-44bc-9140-df5dfc860621" />

4. Select **Create fork**. You now have your own linked copy of the notebook where you can commit changes and pull future updates from your instructor.

---

## Step 4 — Install Git

Git is the version-control engine that runs quietly behind VS Code and your terminal so your computer can talk to GitHub. Expand the section for your operating system below:

<details>
<summary><strong>macOS</strong> — Click to expand</summary>

1. Open the **Terminal** app (`Cmd + Space`, type `Terminal`, press Enter).
2. Check whether Git is already installed:
   ```bash
   git --version
   ```
3. If macOS prompts you to install **Command Line Developer Tools**, accept and wait for installation to finish.
4. *(Alternative using Homebrew)*: If you prefer Homebrew, install it from [brew.sh](https://brew.sh/), restart Terminal, verify with `brew --version`, and run:
   ```bash
   brew install git
   ```
   <img width="1078" height="535" alt="Homebrew homepage showing the installation command to copy and paste into macOS Terminal" src="https://github.com/user-attachments/assets/4ab67b2f-10df-4fd6-b656-45688777dffd" />

</details>

<details>
<summary><strong>Windows</strong> — Click to expand</summary>

1. Download the official installer from [git-scm.com/download/win](https://git-scm.com/download/win).
2. Run the installer and keep the default options (ensuring *"Git from the command line and also from 3rd-party software"* is selected).
3. Close and reopen **PowerShell**, **Command Prompt**, or **Git Bash**, then verify:
   ```bash
   git --version
   ```

</details>

<details>
<summary><strong>Linux (Debian / Ubuntu)</strong> — Click to expand</summary>

Open your terminal and run:

```bash
sudo apt update && sudo apt install git
git --version
```

</details>

---

## Step 5 — Configure Your Git Identity (One-Time Setup)

Tell Git your name and email so every commit in your notebook is properly attributed to you. Use the **same email address** linked to your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.edu"
```

---

## Step 6 — Clone Your Notebook Repository to Your Computer

Cloning downloads a full working copy of your GitHub notebook onto your computer.

1. Open **your** notebook repository (or your fork) on GitHub.
2. Select the green **Code** button and copy the **HTTPS** URL.

<img width="1285" height="462" alt="GitHub repository Code dropdown menu with the HTTPS repository URL and copy button displayed" src="https://github.com/user-attachments/assets/43cb1ab4-0d28-4f00-90e0-569ebcf57f97" />

3. Open your terminal, navigate to the folder where you keep schoolwork (for example, `Documents`), and run:

```bash
git clone https://github.com/your-org-or-username/your-notebook-name.git
```

*(Replace the URL above with the exact link you copied.)*

4. Confirm that your notebook folder now appears on your computer (for example, in Finder on macOS or File Explorer on Windows).

> [!WARNING]
> **Enterprise or HTTPS login error?** If GitHub rejects your password or displays an institutional Enterprise authentication error when cloning or pushing, follow our step-by-step **[SSH Key Setup Guide](01b-ssh-setup.md)** instead of HTTPS.

---

## Step 7 — Open Your Notebook in VS Code

[Visual Studio Code (VS Code)](https://code.visualstudio.com/download) is a free editor that lets you write Markdown, preview formatted lab entries side by side, and commit/push to GitHub with clicks instead of terminal commands.

1. Download and install VS Code from [code.visualstudio.com/download](https://code.visualstudio.com/download).
2. Open VS Code and select the **Explorer** icon (two overlapping pages) on the top-left sidebar.

<img width="1241" height="945" alt="VS Code window highlighting the Explorer icon in the top-left Activity Bar" src="https://github.com/user-attachments/assets/8ecb8655-5322-4984-86c1-d17e3dee1d80" />

3. Select **Open Folder** and choose the notebook folder you cloned in **Step 6**.

<img width="1058" height="948" alt="VS Code Explorer panel showing the Open Folder button to select a cloned notebook directory" src="https://github.com/user-attachments/assets/54b3bd92-e514-4470-bbe3-9400fdc88c2f" />

4. Browse your notebook folders in the left Explorer pane and open your `README.md` or your first lab entry (for example, inside `Notebooks/` or `experiments/`).

---

## Step 8 — Make Your First Commit & Push

Practice the complete **Edit → Save → Stage → Commit → Push** workflow now:

1. **Edit a file:** Open `README.md` or your first lab entry in VS Code and add your name, course, or a short test note. VS Code marks modified files in the Explorer sidebar.

<img width="508" height="514" alt="VS Code editor showing a modified Markdown lab entry with unsaved edits" src="https://github.com/user-attachments/assets/6385bb4a-4d41-4f64-b181-f7eb91b641a4" />

   > [!TIP]
   > To preview how your formatted Markdown will look on GitHub, select the **Open Preview to the Side** icon in the top-right corner of the editor tab (or press `Cmd + Shift + V` on macOS / `Ctrl + Shift + V` on Windows).

<img width="1025" height="462" alt="VS Code toolbar highlighting the Open Preview to the Side button for viewing rendered Markdown" src="https://github.com/user-attachments/assets/8c6995d9-cbb0-4c19-b3bf-76aac2beed07" />

2. **Save locally:** A solid dot next to the filename tab indicates unsaved changes. Press `Cmd + S` (macOS) or `Ctrl + S` (Windows/Linux) to save.

<img width="486" height="452" alt="VS Code editor tab showing the white dot indicator for unsaved file changes" src="https://github.com/user-attachments/assets/f6424657-17af-47ab-83de-fedff195ca1e" />

3. **Open Source Control:** Select the **Source Control** icon (which looks like a branching tree/fork) on the left sidebar.

<img width="1052" height="543" alt="VS Code Activity Bar highlighting the Source Control branching icon on the left sidebar" src="https://github.com/user-attachments/assets/5ebdc3ea-0c6f-4182-ab9c-9f833ced5534" />

4. **Stage your changes:** Hover over the modified file under **Changes** and select the **`+` (Stage Changes)** icon. Only files moved into **Staged Changes** will be included in your commit.

<img width="303" height="203" alt="VS Code Source Control Changes list showing the plus icon to stage a modified notebook file" src="https://github.com/user-attachments/assets/0fb6be3e-2b97-4ea8-b177-06737440d602" />

5. **Write a commit message and push:** Type a short, meaningful description in the message box above the Commit button (for example, `Add student info to Lab 1 entry`). Open the dropdown arrow next to **Commit** and select **Commit & Push**.

<img width="459" height="282" alt="VS Code Source Control panel showing the commit message box and the Commit dropdown menu with Commit and Push" src="https://github.com/user-attachments/assets/7fb3463d-cf76-476a-917e-1c98480e00ae" />

6. *(If you clicked Commit without writing a message)*: VS Code opens a commit message editor tab. Type your summary on the first line, save, and close the tab to complete the commit, then select **Sync Changes / Push**.

<img width="482" height="872" alt="VS Code COMMIT_EDITMSG editor tab prompting for a commit description before finalizing the commit" src="https://github.com/user-attachments/assets/2e099f3e-fdbd-4c20-b12e-efb67a78bc0b" />

<details>
<summary><strong>Prefer the Command Line?</strong> View the equivalent terminal commands</summary>

```bash
git status
git add .
git commit -m "Add initial notebook info"
git push
```

</details>

7. **Verify on GitHub:** Refresh your repository page in your web browser — your updated file and commit message should now appear!

---

## Step 9 — Keep Your Notebook Synced *(If Using a Fork)*

If your course uses **Option B (Forked Repository)** and your instructor adds new lab templates or announcements to the main course repository:

1. Open **your forked repository** on GitHub.
2. Select **Sync fork** → **Update branch** to pull instructor updates into your GitHub copy.

<img width="1206" height="710" alt="GitHub forked repository page showing the Sync fork dropdown button above the file list" src="https://github.com/user-attachments/assets/27aa58cb-a167-4dfc-8614-42def7378c6f" />

3. In VS Code, open the **Source Control** panel and select the **Sync / Pull** icon next to your repository name so your computer receives the latest files too.

<img width="313" height="392" alt="VS Code Source Control Repositories view showing the circular sync icon next to the notebook repository name" src="https://github.com/user-attachments/assets/03544632-fe33-4402-a1f0-3c5f9f8e7109" />

---

## Step 10 — Share Access & Submit Entries *(Course-Specific)*

- **If your repository is inside an instructor-managed Organization (Option A):** Your instructor and TAs already have access automatically.
- **If you created a personal fork (Option B):**
  1. Open your repository on GitHub and go to **Settings → Collaborators**.
  2. Select **Add people** and add your instructor and teaching assistant(s) using the GitHub usernames listed on your course syllabus.
  3. Set the permission level requested by your instructor (typically **Read** or **Write/Editor** if they leave direct edits).
- **Submitting an entry in your LMS (e.g., Moodle, Canvas, Blackboard):** Open the specific lab entry `.md` file on GitHub, copy its full web URL from your browser's address bar, and paste that link into your course assignment submission.

---

## Verification Checklist

Before moving on, confirm you have completed every step:

- [ ] GitHub account created with 2FA enabled.
- [ ] Personal notebook repository exists on GitHub (via Organization or Fork).
- [ ] Git installed (`git --version` works) and global `user.name` / `user.email` configured.
- [ ] Notebook cloned locally and opened in VS Code (or your preferred editor).
- [ ] First commit pushed and visible on GitHub.

> [!TIP]
> **Check Your Understanding (LO 2):** Can you **explain** in one sentence the difference between *saving* a file in VS Code, *committing* it, and *pushing* it to GitHub?

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [Student Guidelines](README.md) | [1. Getting Started](#1-getting-started-with-github) | [2. Structuring Your Lab Notebook](02-notebook-structure.md) |
