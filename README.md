# APSC, UPSC & CDSE All-in-One PYQ Master Tracker

An interactive, single-file static web app for **APSC CCE**, **UPSC CSE**, and **UPSC CDSE** exam preparation. Zero build step or backend required — host directly on **GitHub Pages**.

## What's Inside
- **7,931 Prelims MCQs** (1,042 Assam-tagged) mapped under the 7 GS Paper-I syllabus topics (`i`–`vii`):
  - **APSC CCE Prelims**: 1,166 MCQs
  - **APSC Allied GS Exams**: 1,826 MCQs
  - **UPSC CSE Prelims (1995–2026)**: 2,515 MCQs
  - **UPSC CDSE GK (2007–2026)**: 2,424 MCQs (including CDS I & II 2024–2026 with full solutions)
- **Mains PYQ Trackers**: APSC Mains (unified view) & UPSC Mains (1,057 PYQs)
- **Interactive Mock Test Builder** (2-hour auto-submit timer + **Review & Recall** page):
  - **APSC Prelims Mock**: 100 Qs (33% Assam + 67% General) · `+2 / −0.5` (Max 200)
  - **UPSC Prelims Mock**: 100 Qs (0% Assam Qs) · `+2 / −0.667` (Max 200)
  - **CDSE GK Mock**: 120 Qs (0% Assam Qs) · `+0.833 / −0.278` (Max 100)
- **Progress Persistence**: Checkboxes and mock test history save automatically in the browser's `localStorage`.

## How to Host on GitHub Pages
1. Unzip this file to find `index.html`, `.nojekyll`, and `README.md`.
2. Create a new public (or private, with GitHub Pro) repository on GitHub (e.g., `apsc-upsc-tracker`).
3. Upload `index.html`, `.nojekyll`, and `README.md` to the root of the `main` branch (via **Add file → Upload files** or `git push`).
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, then click **Save**.
6. Wait ~1–2 minutes and open your live site at `https://<your-username>.github.io/<repo-name>/`.
