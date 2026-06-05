# Budget &amp; Debt Planner

A single-page personal finance app with two tools:

- **Tracker** — log one-time and recurring income/expenses, see monthly spending by category, and keep a shared list of debts.
- **Debt planner** — model an avalanche payoff (highest APR first), split your surplus between savings, investments, and extra debt paydown, and watch interactive charts of your debt balances, account balances, and net worth over time.

Everything runs in the browser. Your data is stored locally on your device via `localStorage` — nothing is sent to a server.

It's fully responsive and works on both desktop and mobile (with a slide-in menu and a floating add button on small screens).

---

## Run it locally

It's just one static HTML file — you can open `index.html` directly in a browser, or serve it:

```bash
npx serve .
```

Then open the URL it prints (usually http://localhost:3000).

---

## Deploy to Vercel (via GitHub)

### 1. Put it on GitHub

Create a new repository on GitHub, then from this folder:

```bash
git init
git add .
git commit -m "Initial commit: budget & debt planner"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

(Replace `YOUR_USERNAME/YOUR_REPO` with your actual repo.)

### 2. Connect to Vercel

1. Go to **https://vercel.com** and sign in with your GitHub account.
2. Click **Add New… → Project**.
3. Select the repository you just pushed.
4. Vercel will auto-detect this as a static site. You don't need to change any build settings — leave the framework preset as **Other**, and leave the build/output settings empty.
5. Click **Deploy**.

That's it. Vercel gives you a live URL (like `your-repo.vercel.app`), and every time you `git push` to `main`, it redeploys automatically.

### Or deploy without GitHub (Vercel CLI)

```bash
npm i -g vercel
vercel
```

Follow the prompts. Run `vercel --prod` to push a production deployment.

---

## Project structure

```
.
├── index.html      ← the entire app (HTML, CSS, and JS in one file)
├── vercel.json     ← static hosting config + security headers
├── package.json    ← metadata and a local "serve" script
├── .gitignore
└── README.md
```

## Notes

- **Your data lives in your browser.** Clearing site data, using a different browser, or switching devices means you start fresh. Consider exporting/backing up important numbers elsewhere.
- The only external dependency is **Chart.js**, loaded from a CDN at runtime — so the app needs an internet connection to render the charts.
- Projections are estimates based on the inputs you provide. Real interest, returns, and expenses vary. This is a planning aid, not financial advice.

## License

MIT — do whatever you like with it.
