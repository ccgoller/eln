[Home](README.md) / **Accessibility Guidelines**

# Accessibility Guidelines for This Repository and Electronic Lab Notebooks (ELNs)

This document defines the accessibility standards for all tutorials, templates, and student/instructor notebooks built with this resource. Following these practices makes scientific documentation usable for screen-reader users, learners on mobile devices, and collaborators working across different tools.

---

## Document Structure & Plain Language

- Use **one `H1` (`#`) heading** per page.
- Follow logical heading levels (`#` → `##` → `###`) without skipping levels.
- Write concise, descriptive section headings and short, scannable paragraphs.
- Prefer plain language and define acronyms on first use (for example, *Electronic Lab Notebook (ELN)*).

---

## Links

- Use **descriptive link text** that makes sense out of context:
  - **Good:** `Read the [Instructor Setup Guide](instructor-setup/README.md).`
  - **Avoid:** `Click [here](instructor-setup/README.md).`
- Do not underline plain text that is not a link.

---

## Images, Screenshots, and Diagrams

- Every `<img>` tag or Markdown image **must include meaningful `alt` text** describing what the image shows or teaches (avoid auto-generated filenames such as `Screenshot 2026-08-14...`).
- Every visual diagram (including **Mermaid** diagrams) should be paired with a concise **text description** immediately below it.
- Ensure every critical instructional step is understandable in text alone — screenshots should reinforce instructions, not replace them.
- **Never use a screenshot of a spreadsheet or data table:** upload the underlying `.csv`/`.tsv` file to `data/` and summarize key values in a real Markdown table.

---

## Tables

- Include a clear header row (`| Column | ... |`) in every table.
- Keep cells concise and scannable.
- Use tables for structured data and comparisons — not purely for visual page layout.

---

## Color, Icons, and Emphasis

- Never rely on color alone to communicate meaning (pair status colors with clear text labels such as `Pass`, `Needs revision`, or `Warning`).
- Use bold text sparingly for emphasis, not as a substitute for proper Markdown headings.
- Use emojis and icons purposefully so screen-reader navigation remains clean and uncluttered.

---

## Code and Commands

- Use fenced code blocks with language identifiers (such as ```` ```bash ```` or ```` ```markdown ````).
- Keep command examples copy-paste ready and clearly mark placeholders (`your-org`, `you@example.edu`).
- Briefly explain the expected outcome after running a command.

---

## File Naming and Organization

- Use lowercase, hyphenated filenames with no spaces (for example, `01-getting-started.md`, `01b-ssh-setup.md`).
- Group related guides and templates in predictable folders with clear navigation links.

---

## Review Checklist (Before Merging or Submitting)

- [ ] One `H1` heading per page and valid heading hierarchy (no skipped levels).
- [ ] All links use descriptive text and point to valid destinations.
- [ ] Every image and screenshot includes meaningful alt text.
- [ ] Visual diagrams include a plain-text description.
- [ ] No instructions rely on color alone.
- [ ] Every table has a header row and no raw data screenshots are used.
- [ ] Instructions remain clear without relying solely on screenshots.

---

| ← Back | ↑ Top |
| :--- | ---: |
| [Main README](README.md) | [Accessibility Guidelines](#accessibility-guidelines-for-this-repository-and-electronic-lab-notebooks-elns) |
