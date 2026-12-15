# SmartFeed AI

Visual screening prototype for dairy feed. Only the frontend is implemented here. History and analytics use sample records.

## Run the interface

Open frontend/index.html in Chrome for local photo checks. For API integration, run the following from this folder with Python installed.

    python -m http.server 5173 --bind 127.0.0.1

Open http://127.0.0.1:5173/frontend/ and choose New scan → Backend setup. Apply the API base URL, choose a photo and select Analyse feed. Reapply the URL after reloading. The backend must be running separately.

## Team workflow

- Nilesh owns frontend/. Member 2 owns backend/ and model integration. Member 3 owns database/. Member 4 owns tests/ and coordinates merges.
- Start on main, fetch and pull changes, then create a fresh branch for one task.
- Commit only your task files, publish or push your branch and open a pull request into main. Include what changed and how you tested it.
- Ask one teammate to review before merging. Never commit passwords, .env files, private keys, raw farmer photos or service account credentials.
- First milestone is a labelled test response in the scanner. Follow with real inference and authenticated history.
