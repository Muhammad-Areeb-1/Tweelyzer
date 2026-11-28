# Tweelyzer Frontend

React web app for Tweelyzer. Paste a Twitter/X post URL and get its sentiment, whether it makes a factual claim, and an evidence-backed fact-check verdict.

## Features

- Tweet preview with author and engagement metrics
- Sentiment breakdown (positive / neutral / negative)
- Claim detection and fact-check verdict with supporting and refuting evidence from the web
- Downloadable text report of the full analysis
- Light and dark themes

## Tech stack

- React + TypeScript
- Vite
- Tailwind CSS + shadcn/ui
- React Router

## Getting started

Requires Node.js 18+ and a running Tweelyzer backend (see the `backend` branch; default `http://127.0.0.1:8000`).

1. Install dependencies:

   ```bash
   npm install --legacy-peer-deps
   ```

2. (Optional) Point the app at a different backend by copying `.env.example` to `.env` and editing it:

   ```bash
   VITE_API_BASE_URL=http://127.0.0.1:8000
   ```

3. Start the dev server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:8080](http://localhost:8080).

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
├── pages/        Home, Analyze, NotFound
├── components/   tweet card, sentiment and fact-check panels, export, theme
│   └── ui/       shadcn/ui primitives
├── lib/          API client (api.ts), report export, utilities
└── types/        API request/response types
```
