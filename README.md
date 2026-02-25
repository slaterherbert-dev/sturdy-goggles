# Personal Finance Budget Wizard

A student-facing, multi-step personal finance budgeting web app. Students progress through 7 interactive steps to build a monthly budget based on income, housing, transportation, insurance, retirement, and additional expenses.

## Running Locally

1. Open `index.html` in a web browser, or
2. Serve the directory with any static file server:
   ```bash
   npx serve .
   ```
   Then open http://localhost:3000

## Deploying to Vercel

1. Install the Vercel CLI: `npm i -g vercel`
2. From this directory, run: `vercel`
3. Follow the prompts to deploy

The `vercel.json` file ensures the app is served correctly. The single `index.html` file contains all HTML, CSS, and JavaScript—no build step required.
