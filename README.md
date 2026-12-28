# OmniHub v3

Mobile-first social super-app prototype preserved from the supplied HTML source.

## Features
- Feed and post creation (photo/video and gradient cards)
- Stories and story privacy controls
- Friends, profile, and inbox views
- Reactions, comments, reposts, and saved posts
- Vertical media viewer
- Light/dark theme
- Browser-local persistence
- Debug console and event log

## Run locally
Open `index.html` in a modern browser, or run `python -m http.server 8000` and visit http://localhost:8000.

## GitHub Pages
Configure **Settings → Pages → Build and deployment → GitHub Actions**. The included workflow deploys the repository root.

## Backend status
This is a browser-side prototype. Authentication, hosted database, real-time messaging, and cloud media storage require backend services and are not included.
