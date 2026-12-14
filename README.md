# Nathan Stuart Culetta — Applied Data Science & AI Evaluation Portfolio

Live Portfolio Website: [https://nathanstuartculetta.github.io](https://nathanstuartculetta.github.io)  
GitHub Profile: [github.com/nathanstuartculetta](https://github.com/nathanstuartculetta)  
LinkedIn: [linkedin.com/in/nathan-stuart-culetta](https://www.linkedin.com/in/nathan-stuart-culetta) | Email: `nathanstuartculetta@gmail.com`  
Location: Toronto, Ontario, Canada (EST / UTC-5)

---

## Overview

Applied Data Scientist and AI Evaluation Specialist with 3+ years of hands-on experience across LLM post-training, fintech experimentation, and enterprise analytics consulting (HBSc in Data Science & Computer Science, Minor in Economics — University of Toronto, CGPA 3.82/4.00).

- **LLM Post-Training & QA:** 1,050+ RLHF and SFT evaluations across TELUS Digital AI Data Solutions (97.4% QA pass rate) and Scale AI (via Outlier).
- **Applied ML & Experimentation:** Production Python/SQL model validation pipelines, A/B test SRM diagnostics, and deposit cohort forecasting at Wealthsimple.
- **Executive Deliverables & Analytics Auditing:** Native PowerPoint reconstruction with defensible change logs and Excel/attribution audits across Deloitte Canada (Omnia AI), Konrad Group, and independent consulting.

---

## Featured Benchmark Repositories

| Project Repository | Problem Domain | Baseline & Verification | Headline Result |
| :--- | :--- | :--- | :--- |
| [`ml-inference-stability-debugger`](https://github.com/nathanstuartculetta/ml-inference-stability-debugger) | ML Inference & Numerical Debugging | Unpatched FP16 transformer inference script; fixed seeds + deterministic CLI unit checks | **14.20 GB -> 10.22 GB (-28.0% peak VRAM)**; 0 NaNs; 100/100 unit checks pass |
| [`multimodal-pptx-slide-benchmark`](https://github.com/nathanstuartculetta/multimodal-pptx-slide-benchmark) | Multimodal Visual-to-Editable QA | 20 static technical/financial screenshots audited against native editability rubric | **<75 min/slide** turnaround with full Markdown rationale change logs |
| [`attribution-srm-audit-playbook`](https://github.com/nathanstuartculetta/attribution-srm-audit-playbook) | Marketing Attribution & Experimentation | Raw GA4, GSC & ad exports vs. CRM revenue tables; chi-square SRM & power checks | **SRM detected (p < 0.01)**; **+14.1% double-count gap**; 6-slide executive action plan |

> **Transparency Note:** Benchmark repositories use public or synthetic datasets and sanitized slide examples (no confidential employer or client data) and clearly separate observed benchmark metrics from commercial deployment assumptions.

---

## Website Architecture & Bundled Assets

This repository hosts a static portfolio website built on the **Spectral** template by HTML5 UP:

- `index.html` — **Portfolio Storefront:** Top-right circular profile avatar, 10-second executive summary, 3 clickable spotlight benchmark cards, 6 proof-backed capability highlights, and direct recruiter links.
- `generic.html` — **Case Studies & Methodology:** Full 5-part technical write-ups with embedded diagnostic previews (Problem & Data Scope, Baseline & Metric Selection, Key Decisions, Known Failure Modes, and Production Next Steps).
- `elements.html` — **Benchmarks, Rubrics & Stack:** Evaluation philosophy, sample Python SRM verification snippet, domain competencies, project & career QA tables, clickable visual proof gallery, and verified credentials.
- `images/` — Web-optimized project preview images and circular profile icon:
  - `images/gpu-memory.jpg` — Project 1 GPU VRAM & stability diagnostic benchmark preview.
  - `images/slide-reconstruction.jpg` — Project 2 before-and-after native PPTX slide reconstruction preview.
  - `images/cross-source-attribution.jpg` — Project 3 GA4 vs. CRM reconciliation & SRM diagnostic preview.
  - `images/profile-avatar.jpg` — Standard top-right header profile icon & browser favicon.
- `assets/` — Spectral CSS, JS, and Font Awesome icon assets (from the original HTML5 UP Spectral package).

---

## Local Preview & GitHub Pages Deployment (Windows PowerShell)

### 1. Preview Locally in Visual Studio Code
1. Extract this portfolio bundle into your Spectral template folder (replacing `index.html`, `generic.html`, `elements.html`, `README.md`, and merging the `images/` folder while keeping `assets/` and `LICENSE.txt`).
2. Open the folder in **Visual Studio Code**, right-click `index.html`, and choose **Open with Live Server**.
3. Confirm the top-right profile icon, all three project visuals, internal case-study links, and GitHub/LinkedIn links load cleanly.

### 2. Publish to GitHub Pages (Free)
Create a **public** repository on GitHub named `nathanstuartculetta.github.io`, then push from PowerShell:

```powershell
git init
git add .
git commit -m "Launch Nathan Stuart Culetta portfolio website"
git branch -M main
git remote add origin https://github.com/nathanstuartculetta/nathanstuartculetta.github.io.git
git push -u origin main
```

Finally, open **Repository Settings -> Pages**, set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**. Your live site will publish at `https://nathanstuartculetta.github.io` within 1–3 minutes.

---

## License & Template Credits

- **Website Template:** Spectral by [HTML5 UP](https://html5up.net) (`@ajlkn`), adapted under the [Creative Commons Attribution 3.0 Unported License](LICENSE.txt).
- **Icons & Libraries:** Font Awesome, jQuery, Scrollex, and Responsive Tools.
- **Portfolio Content & Visual Benchmarks:** © Nathan Stuart Culetta.
