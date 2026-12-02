[Home](../README.md) / [Student Guidelines](README.md) / **1b. SSH Key Setup**

# 1b. SSH Key Setup (Authentication Troubleshooting)

> **When to use this guide:** Follow these steps if cloning or pushing with an **HTTPS** URL fails due to an institutional GitHub Enterprise login error or repeated password prompts.  
> **Estimated Time:** 10 minutes

---

## Why Use an SSH Key?

An **SSH key** works like a secure digital passport stored on your computer. Once you pair your computer's public key with your GitHub account, Git authenticates automatically without asking for a password or token each time you push.

---

## Step 1 — Generate an SSH Key on Your Computer

1. Open your terminal (**Terminal** on macOS/Linux, or **Git Bash / PowerShell** on Windows).
2. Run the command below, replacing the placeholder with the **email address linked to your GitHub account**:

```bash
ssh-keygen -t ed25519 -C "you@example.edu"
```

3. When prompted for a file location (`Enter file in which to save the key`), press **Enter** to accept the default path (`~/.ssh/id_ed25519`).
4. When prompted for a passphrase, you may enter a memorable passphrase for extra security — or press **Enter** twice for no passphrase.
5. Display your **public** key in the terminal:

```bash
cat ~/.ssh/id_ed25519.pub
```

6. **Copy the entire line of output** (starting with `ssh-ed25519 ...` and ending with your email address).

> [!CAUTION]
> Always copy the `.pub` (**public**) file (`id_ed25519.pub`). Never share your private key (`id_ed25519`, without `.pub`).

---

## Step 2 — Add Your Public Key to GitHub

1. Log in to GitHub, click your profile photo in the upper-right corner, and select **Settings**.

<img width="347" height="724" alt="GitHub profile dropdown menu with the Settings option visible" src="https://github.com/user-attachments/assets/a327f91d-7a20-4817-895e-688f5859fd38" />

2. In the left Settings sidebar, select **SSH and GPG keys**.

<img width="337" height="757" alt="GitHub Settings navigation sidebar highlighting SSH and GPG keys" src="https://github.com/user-attachments/assets/3f5b1eb1-515d-4fa0-937a-2932cab2b128" />

3. Select the green **New SSH key** button.

<img width="958" height="99" alt="GitHub SSH keys page showing the green New SSH key button" src="https://github.com/user-attachments/assets/cd729946-ef4f-4402-acc7-1f35dae16e51" />

4. Give your key a descriptive **Title** (for example, `Lab Laptop — MacBook`). Keep **Key type** set to **Authentication Key**, paste your copied public key into the **Key** box, and select **Add SSH key**.

---

## Step 3 — Verify Your SSH Connection

Test that GitHub recognizes your key by running:

```bash
ssh -T git@github.com
```

If asked `Are you sure you want to continue connecting?`, type `yes` and press **Enter**.  
You should see a confirmation message similar to:

```text
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## Step 4 — Clone (or Switch) Your Notebook Using SSH

1. Open your notebook repository on GitHub, click the green **Code** button, select the **SSH** tab, and copy the SSH URL.

<img width="427" height="379" alt="GitHub Code dropdown menu showing the SSH tab selected with the git@github.com URL ready to copy" src="https://github.com/user-attachments/assets/ff96588d-c41a-4c14-9a5d-4fbdbc960e73" />

2. **If you have not cloned yet**, run:

```bash
git clone git@github.com:your-org-or-username/your-notebook-name.git
```

3. **If you already cloned via HTTPS** and want to switch your existing folder to SSH without re-cloning, run this inside your notebook folder:

```bash
git remote set-url origin git@github.com:your-org-or-username/your-notebook-name.git
```

4. Locate your cloned folder on your computer and return to **[Step 7 — Open Your Notebook in VS Code](01-getting-started.md#step-7--open-your-notebook-in-vs-code)**.

---

| ← Back | ↑ Top | Next → |
| :--- | :---: | ---: |
| [1. Getting Started](01-getting-started.md) | [1b. SSH Key Setup](#1b-ssh-key-setup-authentication-troubleshooting) | [2. Structuring Your Lab Notebook](02-notebook-structure.md) |
