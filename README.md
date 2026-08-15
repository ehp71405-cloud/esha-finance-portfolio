# Esha Patel — Finance & Analytics Portfolio

Static recruiter-facing portfolio built with HTML, CSS, and vanilla JavaScript.

## Files

- `index.html` — homepage
- `project-portfolio.html` — flagship project case study
- `styles.css` — site styling and responsive layout
- `script.js` — mobile navigation, current year, reveal animation
- `assets/Esha_Patel_Resume.pdf` — resume download
- `assets/Esha_Patel_Portfolio_Project.xlsx` — project workbook download
- `assets/favicon.svg` — browser icon
- `vercel.json` — enables clean URLs on Vercel

## Run locally

You can simply open `index.html`, or use the VS Code **Live Server** extension.

If using Python instead:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Before publishing

1. Refresh the yellow market-price / benchmark inputs in the Excel workbook if you intend to discuss current performance.
2. Re-check all resume dates and titles.
3. Replace or expand the two “In development” project cards once your DCF/comps and equity-research projects are complete.
4. Test all links on desktop and mobile.

## GitHub push

Create a new empty GitHub repository, then from this folder run:

```bash
git init
git add .
git commit -m "Build finance portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/esha-finance-portfolio.git
git push -u origin main
```

## Vercel

Import the GitHub repository into Vercel. For this static site, no build command is required. Vercel will deploy the files directly.
