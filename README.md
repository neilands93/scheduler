# Scheduler

A single-file, 4-person shift scheduler that runs entirely in the browser. No install, no server, no accounts.

**Live app:** once Pages is enabled (below), your link will be
`https://<your-username>.github.io/<repo-name>/`

## Features
- Drag-to-paint shifts, vacation, sick, and reserved days
- Auto-Schedule that balances hours, prefers 3-day work blocks, caps runs at 4 days (across month boundaries), and spreads weekends fairly
- Non-destructive month switching with auto-save, plus copy/move entries between months
- Undo, version history for comparing options, CSV export, and JSON file backup

## How data works
Each person's schedule is stored **only in their own browser** — nothing is uploaded. The shared link gives everyone the same *tool*; their data stays private and separate. To hand a schedule to someone else, use **⭳ File** to export a JSON backup and **⭱ File** to load it.

## Publish it (one time, ~2 minutes)
1. Create a new GitHub repository (public — required for free Pages).
2. Upload `index.html` (and this README) to the repo.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, then **Save**.
5. Wait ~1 minute, then open the link shown at the top of the Pages settings.

## Updating
Edit `index.html`, commit/push (or re-upload). Everyone gets the new version on their next refresh.
