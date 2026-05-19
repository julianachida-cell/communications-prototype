# Communications — MD3 Prototype

Navigable prototype of the Communications / Campaigns flow, built with React 18 + Material UI 5 themed to Material Design 3 baseline.

## Stack

- React 18 + ReactDOM (UMD via unpkg)
- Material UI v5 with custom MD3 theme (source-color #6750A4)
- Babel Standalone for in-browser JSX
- Single static `index.html`, no build step

## Screens

- Communications Home (List + Calendar toggle)
- All Campaigns (search, filters, grid, action menu)
- Campaign Details (messages table, row actions, preview drawer, delete dialog)
- Message Detail (Content / Audience / Schedule / Activity tabs)
- Calendar view (month grid with scheduled messages)

## Local preview

Open `index.html` directly in any modern browser, or:

```bash
npx serve .
```

## Deploy

This repo is configured for Vercel. Static deploy, no build command needed.
