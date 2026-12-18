# TradeLog — Trading Journal

A dark, responsive React + Vite trading journal. All journal data is saved in this browser using `localStorage`; no account or backend is required.

## Run locally

1. Install Node.js 18 or newer.
2. In this folder run:

   ```bash
   npm install
   npm run dev
   ```
3. Open the local URL printed by Vite.

## Build

```bash
npm run build
npm run preview
```

Vite outputs the production site to `dist/`.

## Deploy to Vercel through GitHub

1. Create a new GitHub repository and push this project to it.
2. In Vercel, choose **Add New → Project**, then import the GitHub repository.
3. Vercel should detect Vite automatically. Use build command `npm run build` and output directory `dist`.
4. Deploy. Future pushes to the connected branch trigger new deployments.

## Data and backups

- Data is stored locally in the browser profile on the device where it was entered.
- Use **System → Export JSON** regularly. **Import JSON** restores a previously exported backup and replaces the current local data after confirmation.
- Deploying the app does not transfer data between devices or browsers. Keep JSON backups somewhere safe.
- Screenshots are stored as data URLs in localStorage. Large images can use substantial browser storage; resize screenshots before uploading when possible.

## Features

Dashboard analytics, equity curve, monthly P&L calendar, model performance, pre-market plans, trade journal, reflections, study library, goals, configurable checklists/models, image lightbox, and JSON backup/restore.
