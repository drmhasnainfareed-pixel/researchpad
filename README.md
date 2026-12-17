# ResearchPad – offline research & clinical audit app

A personal app for planning research projects and clinical audits, building variables, entering data,
working out sample sizes and running basic statistics. It runs fully offline, and all data stays on your phone.

## Put it on your phone (one-time, about 5 minutes)
The app is a small web app (PWA). It must be opened once from a web address, and after that it installs and works offline.

**Option A – GitHub Pages (free, recommended)**
1. Create a free account at github.com → New repository (e.g. `researchpad`), set it to Public.
2. "Add file → Upload files" → upload ALL files in this folder → Commit.
3. Settings → Pages → Source: "Deploy from a branch", Branch: `main` / root → Save.
4. After about 1 minute, open `https://<your-username>.github.io/researchpad/` on your phone.
5. Android (Chrome): menu ⋮ → **Install app / Add to Home screen**. iPhone (Safari): Share → **Add to Home Screen**.

Your data never goes to GitHub. Only the app's code is hosted there, and data is saved on the phone.

**Option B – Open the file directly**
Copy `index.html` to your phone and open it in a browser or HTML viewer. It works offline, but cannot be
"installed" as an app, and some phones restrict this.

## Features
- **Projects**: research studies, clinical audits, QI, reviews; PICO, objectives, hypothesis, inclusion/exclusion, ethics, design tips
- **Variables**: types (continuous, categorical, ordinal, binary, date, text), roles, units, levels, min/max checks, common-variable templates, data dictionary export
- **Data entry**: forms built from your variables, "Save & next", edit or delete, CSV export (Excel/SPSS/R) and CSV import
- **Analysis**: descriptives (mean ± SD, median (IQR), histograms, frequencies), t-test, Mann-Whitney, ANOVA, Kruskal-Wallis,
  chi-square, Fisher's exact, odds ratio and relative risk with 95% CI, Pearson/Spearman correlation, regression line
- **Clinical audit**: criteria and targets, audit-cycle stage tracker, multiple cycles with red/amber/green compliance, re-audit comparison, action plan, report export
- **Tools**: sample size (proportion, mean, two proportions, two means, correlation; finite population and dropout adjustment, with a ready-to-paste protocol sentence),
  "Which statistical test?", random case-note picker, block randomisation list, diagnostic test 2×2 (sensitivity, specificity, PPV, NPV, LR)
- **Learn**: 12 short lessons (research process, PICO/FINER, designs, variables, sampling, sample size, bias, statistics,
  audit vs research vs QI, ethics, data management, reporting guidelines) plus a self-test quiz, useful for teaching
- **Tasks**: checklist with due dates and research/audit templates
- **Backup**: export or restore everything as one JSON file. **Back up regularly**, because clearing browser data erases the app's data.

Statistics are for exploration and teaching. Confirm final analyses in SPSS, R or Stata.
