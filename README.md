# Reset 95

A simple, mobile-friendly, offline-capable personal wellbeing tracker. No accounts, no server and no paid services required.

## Deploy with GitHub + Vercel

1. Create a new GitHub repository called `reset-95`.
2. Upload the **contents** of this ZIP (index.html, sw.js, manifest.webmanifest, icon.svg, README.md) to the repository root, then commit.
3. In Vercel, choose **Add New → Project**, import the GitHub repository and deploy.
4. Framework preset: **Other**. No build command or environment variables are required. Leave the output directory blank/default.
5. Open the Vercel HTTPS address on your phone. On iPhone, use Safari → Share → Add to Home Screen. On Android, use Chrome → menu → Add to Home screen / Install app.

## How data works

- Entries are saved using browser `localStorage` on the device/browser where you use the app.
- Data does **not** automatically sync across your phone and computer. Use **More → Export backup** to download a JSON file and **Import backup** on another device.
- Private browsing or clearing site data may erase entries. Back up regularly.
- After the first successful visit, the service worker caches the app for offline use (subject to browser behaviour).

## Notes

The app starts with 102 kg, a 95 kg first goal, a 7-hour sleep milestone and your existing pickleball routine. Adjust the weight goal under More. It is a habit aid, not medical advice. Persistent fatigue or loss of enjoyment warrants a GP conversation.
