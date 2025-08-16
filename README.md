# FitTrack PWA

A progressive web app for fitness tracking — designed with a shoulder-safe workout plan, workout logging, history, and offline support.

## Features
- Weekly workout plan generator (rotator cuff–safe)
- Workout logger (sets, reps, weight, RPE, shoulder discomfort notes)
- History view with CSV export
- Plan export (JSON)
- Offline-first with service worker
- Installable on iOS/Android/Desktop via PWA

## How to Deploy on GitHub Pages
1. Create a new repo on GitHub, e.g. `fittrack-pwa`.
2. Upload all files from this folder into the repo root (index.html must be at top level).
3. Commit & push.
4. Go to **Settings → Pages**, set source to `main branch / (root)`.
5. Access at `https://<your-username>.github.io/fittrack-pwa/`.

## Local Testing
Open index.html in a browser (some PWA features like service worker require serving from localhost or HTTPS). Use a simple local server:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000


---

## Automatic Deploys (GitHub Actions)
This repo includes `.github/workflows/pages.yml`. After you push to `main`, GitHub Actions will:
1. Configure GitHub Pages
2. Upload your static site
3. Deploy it automatically

If this is your first time enabling Pages with Actions:
- Go to **Settings → Pages** and set "Build and deployment" to **GitHub Actions** (if not already).
- The workflow will publish to the `github-pages` environment and give you the URL.
