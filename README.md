# SSC CGL Tracker

Single-page tracker for the lead and lag measures of an SSC CGL plan: daily hours by subject, questions, Anki and error-log checks, weekly minimums with a traffic-light review, and mock scores against the 350/390 (Mains) and 170/200 (Tier 1) targets.

## Deploy on GitHub Pages
1. Create a new repo (for example `ssc-tracker`) and upload everything in this folder to the repo root.
2. Settings, Pages, Deploy from branch, `main` / root.
3. Open `https://<user>.github.io/<repo>/`.
4. On iPad: Safari, Share, Add to Home Screen.

## Your data
Everything is saved in the browser (localStorage) on each device, under that site's address. Nothing is uploaded and there is no sync between devices.
Use the **Data** tab: copy the backup text to save it, or paste it on another device to restore. Do this before clearing Safari data.
Data from the claude.ai artifact version does not carry over automatically (different address): copy its backup text and restore it here.

## Files
- `index.html` the whole app
- `manifest.webmanifest`, `sw.js` home-screen install and offline use
- `icon-*.png`, `logo.svg` the tape-measure logo
