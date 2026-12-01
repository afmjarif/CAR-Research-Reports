# CAR GitHub Reporting Guide

**Center for Advanced Research (CAR), Manarat International University**

**Author:** AFM Jarif

> If this guide helps you, please give this repository a star. Click the **Star** button at the top right of the page. Thank you! ⭐⭐⭐⭐⭐

---

## About This Guide

All task reports of CAR research assistants are submitted through **GitHub**. This guide teaches you, step by step:

1. How to create a GitHub account
2. How to create a repository
3. How to create folders and files
4. How to write your report in Markdown using `#`, `*`, and `-`
5. How to add links
6. A demo task report to copy from

No experience is needed. Follow the steps in order.

## Table of Contents

- [1. Create a GitHub Account](#1-create-a-github-account)
- [2. Create a Repository](#2-create-a-repository)
- [3. Create a Folder and Files](#3-create-a-folder-and-files)
- [4. Commit and Share the Link](#4-commit-and-share-the-link)
- [5. How to Write Markdown](#5-how-to-write-markdown)
- [6. How to Add Links](#6-how-to-add-links)
- [7. Demo Task Report](#7-demo-task-report)
- [8. Rules and Tips](#8-rules-and-tips)
- [9. Common Problems](#9-common-problems)
- [10. Need Help?](#10-need-help)

---

## 1. Create a GitHub Account

1. Open **https://github.com** in your browser.
2. Click **Sign up**.
3. Enter your **email address**, a **password**, and a **username**.
4. Solve the verification puzzle if it appears.
5. Check your email, find the code from GitHub, and enter it.
6. Choose the **Free** plan.

**Tips for a good profile (it will be seen by others):**

- Use a simple, professional username, for example `habiba-faruk` or `tuhin-ahammed`.
- Add a clear profile photo and your full name.
- Write a short bio, for example: *"Research Assistant, Green AI, CAR, MIU"*.
- Add your LinkedIn link in your profile.
- Turn on two-factor authentication (Settings > Password and authentication) to keep your account safe.

---

## 2. Create a Repository

A **repository** (repo) is a project folder on GitHub where all your reports will live.

1. Log in to GitHub.
2. Click the **+** icon at the top right, then click **New repository**.
3. In **Repository name**, type: `CAR-Research-Reports`
4. Choose **Public**, so the admins can open your link.
5. Tick **Add a README file**.
6. Click **Create repository**.

Your repository link will look like this:

```
https://github.com/YOUR-USERNAME/CAR-Research-Reports
```

---

## 3. Create a Folder and Files

Your repository must have this structure:

```
CAR-Research-Reports/
├── README.md
└── Reports-of-Tasks/
    ├── Task-01-Report.md
    ├── Task-02-Report.md
    └── Task-03-Report.md
```

### Create the folder and your first file together

1. Open your repository.
2. Click **Add file**, then **Create new file**.
3. In the file name box, type: `Reports-of-Tasks/Task-01-Report.md`
4. Typing the **slash ( / )** automatically creates the folder `Reports-of-Tasks`.
5. Write your report in the big editor box (see the [demo report](#7-demo-task-report)).
6. Click **Commit changes** (see the next section).

### How to Upload PDF / Other Files into a Folder

1. **Open the repository** on GitHub.
2. Click the **Add file** button (top-right of the file list).
4. From the dropdown, click **Upload files**.
5. **Drag & drop** your PDF (or other file) into the upload area,
   **or** click **choose your files** to browse and select it.
6. Scroll down to the **Commit changes** section.
7. Enter a short **commit message**.
8. Click **Commit changes**.

### Add more tasks later

Open the `Reports-of-Tasks` folder, click **Add file > Create new file**, and name it `Task-02-Report.md`, `Task-03-Report.md`, and so on.

**Rule for file names:** use letters, numbers, and dashes. Do not use spaces. Write `Task-01-Report.md`, not `task 1 report.md`.

> Note: GitHub cannot create an empty folder. A folder only exists when it has at least one file inside.

---

## 4. Commit and Share the Link

A **commit** saves your changes on GitHub.

1. Click the green **Commit changes** button.
2. In the message box, write a short message, for example: `Add Task-01 report`
3. Choose **Commit directly to the main branch**.
4. Click **Commit changes**.

### Get your link

1. Open your report file, for example `Task-01-Report.md`.
2. Copy the link from the browser's address bar.
3. Send it to the admins in the group.

Your link will look like this:

```
https://github.com/YOUR-USERNAME/CAR-Research-Reports/blob/main/Reports-of-Tasks/Task-01-Report.md
```

### Edit a report later

Open the file, click the **pencil icon** (Edit), make your changes, and commit again. GitHub keeps the history of every change.

---

## 5. How to Write Markdown

**Markdown** is a simple way to format text using symbols. You write the symbols in the editor, and GitHub shows a clean, formatted report. The three most important symbols are `#`, `*`, and `-`.

> Always put a **space** after the symbol. Write `# Title`, not `#Title`.

### 5.1 The `#` symbol: headings

Put `#` symbols and a space at the start of a line to make a heading. More `#` means a smaller heading.

````markdown
# Heading 1 (biggest, use only once, for the report title)
## Heading 2 (main sections, like Summary and My Review)
### Heading 3 (small sections inside a main section)
#### Heading 4 (rarely needed)
````

For a report, use it like this:

````markdown
# Task-01: Paper Reading and Summary

## Paper Details

## Summary

### Main Problem

### Method

## My Review
````

### 5.2 The `*` symbol: bold and italic

Put `*` around text to style it.

| You type | You get | Use it for |
|---|---|---|
| `*italic text*` | *italic text* | Paper titles, new terms |
| `**bold text**` | **bold text** | Labels like **Main Problem:** |
| `***bold and italic***` | ***bold and italic*** | Rarely needed |

Example:

````markdown
**Main Problem:** AI models use a lot of energy.
The paper is called *Sprout*.
````

### 5.3 The `-` and `*` symbols: bullet points

Start a line with `-` or `*` and a space to make a bullet list. Both work the same. Choose one and use it everywhere.

````markdown
- First point
- Second point
- Third point

* First point
* Second point
````

**Nested bullets** (a list inside a list): add two spaces before the symbol.

````markdown
- Method
  - Dataset used
  - Algorithm used
- Results
  - Accuracy
````

Always leave an **empty line** before the start of a list.

### 5.4 Numbered lists

Type a number, a dot, and a space:

````markdown
1. Choose a paper
2. Read it carefully
3. Write the summary
````

### 5.5 The `-` symbol: horizontal line

Three dashes on their own line make a line across the page. Use it to separate sections.

````markdown
---
````

### 5.6 The `>` symbol: quote or note

````markdown
> This is a note or a short quote from the paper.
````

### 5.7 Paragraphs and line breaks

- Leave one **empty line** between paragraphs.
- To start a new line inside a paragraph, add **two spaces** at the end of the line.

### 5.8 Code and inline code

Put single backticks around a short piece of code or a technical term:

````markdown
The model uses `LoRA` for fine-tuning.
````

For many lines of code, use three backticks before and after:

````markdown
```python
print("Hello, CAR")
```
````

### 5.9 Tables

Use `|` to separate columns and `-` for the line under the header:

````markdown
| Algorithm | Time | Result |
|-----------|------|--------|
| Dijkstra | Fast | Better |
| BMSSP | Slower | Worse |
````

### 5.10 Checkbox list

````markdown
- [ ] unfinished item
- [x] finished item
````

### 5.11 The `&` symbol

In normal text, `&` is just a normal character, for example `Research & Development`. It becomes special only in two cases:

- In **web links**, `&` separates parts of the link, for example `https://example.com/search?q=ai&page=2`. Never remove it from a link.
- In **special characters**, which start with `&` and end with `;`:

| You type | You get |
|---|---|
| `&amp;` | & |
| `&lt;` | < |
| `&gt;` | > |
| `&copy;` | © |

### 5.12 Show a symbol as normal text

Put a backslash `\` before the symbol if you do not want it to format:

````markdown
\* this is not a bullet
\# this is not a heading
````

### 5.13 Quick cheat sheet

| Symbol | What it does | Example |
|---|---|---|
| `#` | Heading | `## Summary` |
| `*text*` | Italic | `*Sprout*` |
| `**text**` | Bold | `**Main Problem:**` |
| `-` or `*` | Bullet point | `- First point` |
| `1.` | Numbered list | `1. First step` |
| `---` | Horizontal line | `---` |
| `>` | Quote or note | `> Note` |
| `` ` `` | Inline code | `` `LoRA` `` |
| `[text](link)` | Link | `[Paper](https://...)` |
| `\` | Show a symbol as text | `\*` |

---

## 6. How to Add Links

### A normal link

````markdown
[Text to show](https://example.com)
````

Example:

````markdown
[Read the paper](https://arxiv.org/abs/2406.09246)
````

### A plain link

GitHub turns a full link into a clickable link automatically:

````markdown
https://arxiv.org/abs/2406.09246
````

### A link to another file in your repository

````markdown
[Task-01 Report](Reports-of-Tasks/Task-01-Report.md)
````

### Links to your profiles

````markdown
[GitHub](https://github.com/YOUR-USERNAME)
[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)
````

### An image

````markdown
![Description of the image](images/chart.png)
````

Upload the image to your repository first (Add file > Upload files), then use its path.

### A link to a section on the same page

````markdown
[Go to Summary](#summary)
````

The section name is written in lowercase, with dashes instead of spaces.

---

## 7. Demo Task Report

Copy this template into your `Task-01-Report.md` file and replace the text with your own work.

````markdown
# Task-01: Paper Reading and Summary

**Name:** Your Full Name
**Student ID:** Your ID
**Research Group:** Green AI / HCI / VLA / Quantum AI / Algorithm Optimization
**Submission Date:** 26 November 2026

---

## Paper Details

- **Title:** Full title of the paper
- **Authors and Year:** Author names, year
- **URL:** https://link-to-the-paper

---

## Summary

**Main Problem:**
What problem does the paper try to solve? Why is it important?

**Method:**
What did the authors do? Which model, algorithm, or dataset did they use?

**Results:**
What did they find? Include the main numbers.

**Conclusion:**
What is the main message of the paper?

---

## My Review

**What I Liked:**
What was strong or interesting? Give a reason.

**Weaknesses:**
What was missing or limited?

**How It Helps My Topic:**
How can you use this paper in your own research?

---

## Declaration

- [x] I wrote this report myself in my own words and did not use any AI tools.
````

### A filled example (short)

````markdown
# Task-01: Paper Reading and Summary

**Name:** afm jarif
**Research Group:** Green AI

## Paper Details

- **Title:** Sprout: Green Generative AI with Carbon-Efficient LLM Inference
- **URL:** https://aclanthology.org/2024.emnlp-main.1215.pdf

## Summary

**Main Problem:** Generative AI uses a lot of electricity, which increases carbon emissions.

**Method:** The authors built a framework called SPROUT that asks the AI to give shorter answers when needed.

**Results:** Carbon emissions were reduced by more than 40% while keeping good output quality.

## My Review

**What I Liked:** It balances AI performance and the environment.

**Weaknesses:** It may not help much for requests that need very short answers.

**How It Helps My Topic:** It shows how to reduce the carbon footprint of AI in my Green AI research.
````

---

## 8. Rules and Tips

- Use the exact repository name `CAR-Research-Reports` and the exact folder name `Reports-of-Tasks`.
- Name each file `Task-01-Report.md`, `Task-02-Report.md`, and so on.
- Keep your repository **Public**.
- Write in your own words. **Do not use AI tools** for the summary and review.
- Use a stable paper link that will not expire.
- Write a clear commit message, for example `Add Task-01 report` or `Fix typo in Task-01 report`.
- Submit before the deadline. Reports are recorded for attendance and effort marking.
- Click the **Preview** tab at the top of the editor before committing, to see how your report will look.
- Keep your GitHub and LinkedIn profiles complete and up to date.
- Never put passwords or private information in your repository.

---

## 9. Common Problems

| Problem | Solution |
|---|---|
| My link shows "404 Not Found" | The repository may be private. Go to Settings > Danger Zone > Change visibility > Public. |
| My folder is missing | You may have typed the file name without the slash. Create the file again as `Reports-of-Tasks/Task-01-Report.md`. |
| My heading looks like normal text | Leave a space after the `#` symbol, for example `## Summary`. |
| My bullet points do not work | Leave a space after `-` or `*`, and an empty line before the list. |
| My bold text shows stars | Check that there are two `**` at the start and two `**` at the end, with no space inside. |
| My link is not clickable | Use the format `[text](link)` and check the brackets and parentheses. |
| I made a mistake | Open the file, click the pencil icon, fix it, and commit again. |

---

## 10. Need Help?

If you face any problem, ask in the CAR **General** group or contact the Research Executive team. We are happy to help.

---

**Author:** AFM Jarif
**Center for Advanced Research (CAR), Manarat International University**

If you found this guide useful, please star this repository. ⭐
