# Lawn Bowling Practice Log

A installable web app (PWA) for logging lawn bowling practice sessions — Long,
Short, and Pulled T shots, forehand/backhand, for any number of people and
sessions — with local history, and trend/comparison charts. Works fully
offline once installed; all data stays on the device (IndexedDB), nothing is
sent to a server.

## What's in this folder

- `index.html` — the entire app (UI + logic). Single file, no build step.
- `manifest.json` — PWA metadata (name, icons, colors) used for "Add to Home Screen".
- `service-worker.js` — caches the app so it works offline and loads instantly.
- `vendor/chart.umd.min.js` — Chart.js, bundled locally (not loaded from a CDN),
  so the Compare charts work offline and aren't affected by network
  restrictions or ad-blockers.
- `icons/` — app icons (192px and 512px).

## How the app works

1. **New Log** — choose number of people and number of sessions, then fill in
   the score grid (Forehand / Backhand for Long, Short, and Pulled T, two
   attempts each). Row and column totals calculate live. Add more sessions to
   the same log before saving, or discard.
2. **Save** — once every cell and every name is filled in, **Save log**
   stores it to the on-device database.
3. **History** — browse all saved logs, filter by person or by date, and open
   any log to view it in full or edit/delete it.
4. **Compare**
   - *By date (1 person)*: pick a person and see their total score trend over
     time, plus a per-category (Long/Short/Pulled T) trend line.
   - *By person (1 date)*: pick a date and compare everyone who bowled that
     day, overall and by category.

The score legend (5 = mat width, 3 = mat length, 1 = 2 mats, 0 = X) matches
the original spreadsheet and is shown as dropdown choices and as a reference
strip on the form.

## Installing it on your phone (iOS & Android)

A PWA needs to be served over **https://** for "Add to Home Screen" to turn
it into a real installable app icon (opening a local file directly in a
browser will *work*, but iOS/Android won't offer the install/offline
behavior from a raw file). The easiest free ways to get it onto https:

### Option A — Netlify Drop (fastest, no account needed for a quick test)
1. Go to https://app.netlify.com/drop in a desktop browser.
2. Drag this whole folder onto the page. It gives you a live `https://` URL
   in seconds.
3. Open that URL on your phone (Safari on iOS, Chrome on Android).

### Option B — GitHub Pages (free, keeps a stable URL)
1. Create a new GitHub repository and upload the contents of this folder to
   it (root of the repo, or a `/docs` folder).
2. In the repo Settings → Pages, enable GitHub Pages for that branch/folder.
3. GitHub gives you a URL like `https://yourname.github.io/your-repo/`. Open
   it on your phone.

### Once it's open on your phone
- **iPhone/iPad (Safari):** tap the Share icon → **Add to Home Screen** →
  Add. It now behaves like an installed app (own icon, own window, works
  offline).
- **Android (Chrome):** tap the ⋮ menu → **Add to Home screen** / **Install
  app**. Chrome may also show an automatic "Install" banner.

After installing, the app keeps working without an internet connection —
the service worker caches the app shell, and all your logs live in the
phone's local IndexedDB storage.

## Notes
- Data is stored per-browser/per-device. It does not sync between phones —
  each install has its own local history.
- Clearing your browser's site data (or uninstalling the app) will delete
  the saved logs, so it's worth periodically noting down season totals
  elsewhere if you want a backup.
