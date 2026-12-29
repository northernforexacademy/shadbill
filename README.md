# SHADBILL — Educational Paper-Trading Platform

A responsive, static website prototype for SHADBILL, styled in institutional navy and white.

## Included
- Overview / marketing homepage
- Four simulated account sizes ($5K, $10K, $25K, $50K)
- Trader dashboard with a manual simulated trade journal
- Example challenge objectives and loss references
- Fictional sample leaderboard
- Local demonstration admin panel
- Browser-local persistence using `localStorage`

## Run locally
Open `index.html` in a modern browser. No build tools or server are required.

## Free hosting with GitHub Pages
1. Create a GitHub repository, for example `shadbill`.
2. Upload `index.html`, `styles.css`, and `app.js` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide a public website URL after deployment.

Netlify and Cloudflare Pages can also host these static files on their free tiers; check their current plan limits.

## Important limitations
This is a front-end educational simulation only. It has no broker connection, live price feed, real-money deposits, funded accounts, payouts, user accounts, shared leaderboard, or secure server-side administration. Data is stored in the current browser and is not synchronized between devices.

The challenge values (8% objective, 3% daily loss reference, 6% maximum loss reference) are illustrative defaults for the prototype, not universal prop-firm rules. The app does not implement a full equity-based drawdown engine. Before any real public service is considered, obtain appropriate legal/compliance advice and build a secure backend, authentication, server-side calculations, privacy controls and security testing.
