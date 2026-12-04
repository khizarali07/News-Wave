# News-Wave

## Description

A React news reader that fetches articles from NewsData.io and displays cards by news category.

## Features

- Top, business, entertainment, general, health, science, sports, and technology feeds.
- Article cards with source, image, summary, published time, and a Read More link.
- Infinite scrolling and loading progress indicator.
- About and Contact pages.

## Tech Stack

- React 18 and Create React App.
- React Router DOM for category and information pages.
- NewsData.io REST API.
- `react-infinite-scroll-component`, `react-top-loading-bar`, and `prop-types`.
- Bootstrap classes/styles and custom CSS (Bootstrap is loaded in the app stylesheet).

## Run and Verification

- The Vercel site returned HTTP 200. Local dependencies were not installed in this pass, and the API-backed feed was not exercised.
- `.env.local` is covered by `.gitignore`, but `REACT_APP_*` values are embedded in a browser-delivered React bundle. Treat the NewsData key as public, restrict/rotate it if needed, and use a server proxy for sensitive credentials.
- API requests have no error handling; failed or quota-limited requests can leave the page blank or stuck. Infinite-scroll completion logic also relies on a total-result count the API may not return consistently.
- README claims article detail pages, but source has no article-detail route. Its API-key instructions use a variable name different from the one read in `App.js`.

## Repository and README Review

- The configured public repository exists at [Khizarali07/News-Wave](https://github.com/Khizarali07/News-Wave), and the visible files match the local app.
- README explains setup but is vague about live API behavior, lists detail pages that do not exist, and its example environment variable does not match the app's variable name.
- A local-vs-remote commit comparison was unavailable because Git is not installed or on PATH.
