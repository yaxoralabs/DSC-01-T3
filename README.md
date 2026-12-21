# Logistics Delivery Data Quality & Statistics

**Domain:** Data Science | **Difficulty:** Beginner

Build **Logistics Delivery Data Quality & Statistics** to prepare a public logistics dataset by handling missing values or duplicate rows and produce descriptive statistics summarizing delivery performance.

---

## Project Overview

Logistics analysts need to identify data quality issues and understand basic delivery performance from operational records. Build a data analysis project that prepares a public logistics dataset by handling missing values or duplicate rows and produces descriptive statistics summarizing delivery performance.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── notebooks/                 # Workspace for notebooks deliverables
├── data/                      # Workspace for data deliverables
├── reports/                   # Workspace for reports deliverables
├── DATA.md                    # Dataset source, licence, row count & column count
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Review Project Requirements & Prerequisites
Read **[REQUIREMENTS.md](./REQUIREMENTS.md)** carefully and ensure your local runtime tools (matching your chosen stack) are installed before starting.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want Python (pandas or Polars) or R (dplyr) in Jupyter from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Dataset Selection & `DATA.md`:** Place your public logistics dataset (1,000+ rows, 6+ columns, with missing values/duplicates) in `data/` and document it in `DATA.md`.
2. **Data Inspection Notebook:** Load the dataset in `notebooks/` and inspect missing values and duplicate rows.
3. **Data Cleaning & Summary:** Clean missing/duplicate records and commit the before/after row & count summary in `reports/`.
4. **Descriptive Statistics Report:** Compute at least five numerical summary measures (e.g., count, mean, median, std, min/max) and commit the report in `reports/`.
5. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `.venv/`, `__pycache__/`, and `.ipynb_checkpoints/` (ensure your dataset or download script, `DATA.md`, notebooks, and reports ARE committed) are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Logistics Delivery Data Quality & Statistics"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
