# DV 101 · Study Guides

Interactive study guides and a question bank for **Design, Development & Programming** (Phase 1 — Understand).

Everything is plain HTML with no build step and no dependencies. Open `index.html` in a browser and start from there.

## Contents

| File | Topic |
|------|-------|
| `index.html` | Home page linking everything |
| `question-bank.html` | 196 practice questions (166 multiple choice, 30 essay) |
| `week1-2.html` | Understanding the Digital Product |
| `week3-1.html` | Website Anatomy & UI Patterns (Part 1) |
| `week3-2.html` | Website Anatomy & UI Patterns (Part 2) |
| `week4-4a.html` | Lecture 4A: Define the Problem |
| `week4-4b.html` | Lecture 4B: Explore Ideas |
| `ch4.html` | Chapter 4 (Lecture 4C): Structure & Wireframe |

## Features

**Study guides**
- Full lecture summaries with an interactive quiz at the end
- Arabic translation toggle for the content
- Dark teal theme, responsive on desktop and mobile
- "← Index" button on every page to return home

**Question bank**
- **Practice mode:** choose topics and question count (10 / 20 / 30 / 50 / all), shuffle questions and options, get instant feedback with an explanation, see a score breakdown by topic, and retry only the questions you missed
- **Past mistakes:** a filter that collects every question you have answered wrong across sessions
- **Essay mode:** write your own answer first, reveal the model answer, and mark each question "Got it" or "Need review" with a progress bar
- **Browse mode:** search all questions and answers in one list

Progress, mistakes and essay drafts are saved in the browser's `localStorage` on your device. Clearing site data resets them.

## Run locally

Keep all files in the same folder, then open `index.html`. No server is needed.

## Deploy with GitHub Pages

1. Put all files in the **root** of the repository (not inside a subfolder).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://USERNAME.github.io/dv101-study-guides/`.

## Notes on the question bank

- The 166 multiple-choice questions are collected from the quizzes inside the six study guides, with their original wording, answers and explanations.
- The 30 essay questions and their model answers were written to follow the content and terminology of the guides. Review them against your lecture slides before relying on them for exams.

## Structure

```
dv101-study-guides/
├── index.html
├── question-bank.html
├── week1-2.html
├── week3-1.html
├── week3-2.html
├── week4-4a.html
├── week4-4b.html
├── ch4.html
└── README.md
```
