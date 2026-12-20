# Business Command Center

A static, Vercel-deployable dashboard prototype for an AI automation company in the automotive and industrial manufacturing industry.

## Deploy on Vercel

1. Sign in at https://vercel.com.
2. Select **Add New → Project**.
3. Import the GitHub repository **RanjithaHR/business-command-center**.
4. Choose **Other** as the framework preset.
5. Leave Build Command and Output Directory empty/default.
6. Select **Deploy**.

No environment variables or build step are required for this static prototype.

## Local preview

Open `index.html` in a browser.

## Prototype limitations

- All built-in figures and records are fictional demo data.
- Records created in the browser are saved in that browser's local storage only.
- PostgreSQL, authentication, role enforcement, Google Sheets OAuth, email alerts and the AI provider are not connected.
- CSV export is available in the prototype; Excel/PDF report generation is not implemented.
- Do not use this prototype as a live system of record or for financial decisions.

## Technology

- Static HTML, CSS and JavaScript
- No build tooling required
- Vercel static deployment
