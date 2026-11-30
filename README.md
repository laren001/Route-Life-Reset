# Route: Life Reset

One installable web app (PWA) for the two-year reset and the route out of the country: daily habits, IELTS mocks, savings goals and the plan to February 2028.
No accounts, no server. Data is stored in your own browser, on one device.

## Put it on GitHub Pages

1. Create a new repository on GitHub (public, so Pages is free).
2. Upload these files to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-512.png`, `LICENSE`, `.gitignore`.
3. Go to Settings, then Pages. Under Build and deployment choose Deploy from a branch, then `main` and `/ (root)`, and save.
4. After a minute, open `https://<username>.github.io/<repo>/`.

## Install on your iPhone

1. Open the link in Safari.
2. Tap Share, then Add to Home Screen.
3. Open it once with data on, then check it with airplane mode on.

## Your data

Clearing Safari data or deleting the app erases it. Use Plan, then Copy backup, and paste it somewhere safe now and then. Restore from backup loads it on another device.

## Updating

After you change a file and push, reload the app twice. If the change does not appear, bump the cache name in `sw.js` (`route-life-v1` to `route-life-v2`).

## License

MIT. See `LICENSE`.
