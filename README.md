# News-Wave

News aggregator demo created during the Code With Harry course. The app shows news items in cards, supports simple routing for details and demonstrates fetching data (or using a static list), components decomposition and responsive layout.

## Features

- Display list of news articles
- Article detail pages
- Responsive navigation and layout

## Tech

- React (Create React App)
- Plain CSS

## Environment

- Production site: [News-Wave on Vercel](https://news-wave-psi.vercel.app).
- The app reads its News API key from `REACT_APP_api_key`. Set that variable in `.env.local` for local development or in Vercel for deployments; do not commit the key.

Example `.env.local` (CRA):

```
REACT_APP_api_key=your_api_key_here
```

## Run locally

```powershell
npm install
npm start
```

## Notes

- Static content is available in `text.txt` and components live under `src/Component`.
- The Vercel project is connected to this GitHub repository and deploys pushes to `main`.

---
