# Reset 95 V3

## What's new
Sleep trend chart on Sleep and Progress tabs, showing up to 14 logged nights, an average and a dashed 7-hour goal line. Weight chart, coaching, food, activity, reminders, wellbeing and backup features remain included.

## Update GitHub / Vercel
1. Download and unzip this package.
2. Replace the files in the root of your existing GitHub Reset 95 repository with the five app files in this ZIP (`index.html`, `app.js`, `sw.js`, `manifest.webmanifest`, `icon.svg`).
3. Commit changes. Vercel should deploy automatically.
4. On Android, reopen the app. If an old version is cached, close and reopen it.

## Data
Uses the same `reset95-v2` browser localStorage key as V2, so V2 logs should remain available when deploying to the **same Vercel domain and browser**. Export a backup from V2 first, just in case. No cloud sync. V1 uses a different storage key and is not automatically migrated.

## Reminders
In-app notifications only work while the app is open and the browser permits them. For alerts when closed, use More > Download calendar reminders, then import into your Android calendar and allow alerts. Reliable closed-app web push would require server infrastructure.
