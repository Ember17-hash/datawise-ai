# DataWise AI

**The Personal Data Analysis Assistant & Interactive Learning Academy**

Live Demo: **[https://ember17-hash.github.io/datawise-ai/](https://ember17-hash.github.io/datawise-ai/)**  
Repository: **[https://github.com/Ember17-hash/datawise-ai](https://github.com/Ember17-hash/datawise-ai)**

DataWise AI combines a real in-browser data analysis workspace, an interactive analytics academy, a guided portfolio builder, and a gamified learning adventure powered by **Byte** (your animated AI companion) and **DataBot** (your virtual pet).

---

## Features

### Analytics & Workspace
- **Data Analysis Workspace:** Upload real `.csv`, `.tsv`, `.json`, `.xlsx`, or `.xls` files (or explore 3 built-in sample datasets). Automatically detects missing values, duplicate records, formatting issues, and IQR outliers, with one-click cleaning, descriptive statistics, correlation matrices, and cleaned CSV export.
- **Data Visualisation Studio:** Build Bar, Line, Pie, Histogram, Scatter, Box Plot, and Correlation Heatmap charts with plain-English explanations and PNG export.
- **AI Data Analyst Mode:** Ask natural-language questions about your active dataset and get real, computed insights, charts, and downloadable HTML reports.

### Learning Academies
- **Excel Academy:** Interactive formula evaluator (`SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN`, `IF`, `XLOOKUP`) plus beginner-to-advanced lessons.
- **SQL Learning Centre:** Working in-browser SQL query editor (`SELECT`, `WHERE`, `JOIN`, `LEFT JOIN`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, aggregates) and an animated SQL JOIN visualizer.
- **Statistics & Probability Academy:** Interactive Outlier vs. Mean/Median simulator, animated Dice Probability lab, and Bayes' Theorem calculator.
- **Power BI Studio:** Live cross-filtered mini-dashboard simulator with slicers, Star Schema overview, and DAX examples.
- **Python Lab:** Guided Pandas, NumPy, Matplotlib, and Seaborn lessons with an interactive code preview runner.
- **Learning Centre:** Progressive quizzes with instant feedback and a downloadable progress certificate.

### Gamification & Companions
- **Byte (AI Companion):** Animated SVG robot with 7 dynamic expressions, clickable chat drawer, and unlockable skins.
- **DataBot (Virtual Pet):** Grows through 5 levels as you earn XP, with feeding, outfits, and room backgrounds.
- **6 Data Mini-Games:** Data Detective, Guess the Graph, SQL Escape Room, Statistics Challenge, Excel Formula Race, and Spot the Error.
- **Daily Missions, Mystery Boxes & Badges:** Persistent browser progress saved via `localStorage`.
- **Portfolio Project Builder:** Guided business case-study templates with one-click HTML report export.

### Modes & Accessibility
- **Fun Learning Mode** & **Professional Mode**
- **Light & Dark Themes**
- **Sound Effects Toggle**, **Reduced Motion**, and **Text Size Readability** controls
- **Responsive Design** for desktop, tablet, and mobile

---

## Tech Stack

- Single self-contained `index.html` (no build step or backend required)
- [Tailwind CSS](https://www.google.com/search?q=https%3A%2F%2Ftailwindcss.com%2F) (CDN)
- [Chart.js](https://www.google.com/search?q=https%3A%2F%2Fwww.chartjs.org%2F)
- [SheetJS (xlsx)](https://www.google.com/search?q=https%3A%2F%2Fsheetjs.com%2F) for Excel parsing
- [Lucide Icons](https://www.google.com/search?q=https%3A%2F%2Flucide.dev%2F) & [canvas-confetti](https://www.google.com/search?q=https%3A%2F%2Fwww.npmjs.com%2Fpackage%2Fcanvas-confetti)
- Web Audio API for synthesized sound effects

---

## Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/Ember17-hash/datawise-ai.git
   ```
2. Open `index.html` in any modern web browser.

---

## Privacy

All uploaded datasets and learning progress stay strictly inside your browser (`localStorage` and in-memory processing). Nothing is sent to an external server.
