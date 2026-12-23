# kareembullard.github.io

Live: [https://kareembullard.github.io/](https://kareembullard.github.io/)

Portfolio hub linking every live app in this GitHub account — personal systems catalogs, calculators, quizzes, and project dashboards — plus a certifications and skills wall.

## What it is

A single static `index.html`, no build step, no framework. Because this repo is named `<username>.github.io`, GitHub Pages serves it at the account root instead of under a `/repo-name/` path.

- **Personal Systems Suite** — systems-catalog-explorer-web, tool-inventory-browser-web, snippet-launcher-web, product-income-calculator-web, food-inventory-web, quick-capture-web
- **Quizzes & Utilities** — powerbi-quiz (Quiz Arcade), ai-studio-renamer
- **Project Dashboards** — pm-dashboard, agency-dashboard, sacrifice-metrics
- **Certifications** — Power BI PL-300, Azure AZ-104/AZ-900, CompTIA Security+/A+/Project+
- **Tools & Skills** — pulled from my Business Skills profile note

Each app card links to its live GitHub Pages URL and its source repo. Screenshots are used where a repo already had one (the dashboards, powerbi-quiz); the rest use an icon matching the app's own emoji.

## Run locally

Just open `index.html` in a browser — no build step, no server required.

## Updating

To add a new app: add an entry to the relevant array in the `APPS` object in `index.html` (name, icon or screenshot filename in `assets/screenshots/`, description, repo name). To update certifications or skills, edit the `CERTIFICATIONS` / `SKILLS` arrays the same way.
