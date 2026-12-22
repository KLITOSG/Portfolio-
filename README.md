# Kleitos Gaitanos — Portfolio

A responsive, static portfolio website built with semantic HTML, CSS and vanilla JavaScript. It can deploy to GitHub Pages or Firebase Hosting without a build step.

## Before publishing

1. Open `index.html`.
2. Review the project descriptions and only keep details that accurately reflect the current state of each repository.
3. If you have a CV PDF, add it under `assets/` and add a clearly labelled download link.

## Run locally

Open `index.html` in a browser, or use VS Code Live Server.

## Deploy with GitHub Pages

1. Push the contents of this folder to the root of a public GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for the deployment to finish and open the Pages URL.
6. In the Pages settings, make sure **Enforce HTTPS** is enabled when the certificate is ready.

## Deploy with Firebase Hosting

1. Install the Firebase CLI: `npm install -g firebase-tools`.
2. Sign in with the Google account that owns the Firebase project: `firebase login`.
3. Select the Firebase project: `firebase use --add`.
4. Deploy the site: `firebase deploy --only hosting`.

The included `firebase.json` publishes this folder as static files. Firebase Hosting serves deployed sites over HTTPS.

## Security and reliability notes

- No API keys, passwords, tokens or private configuration are used in this static site.
- No third-party JavaScript libraries or trackers are loaded.
- External links use `rel="noopener noreferrer"` when opened in a new tab.
- The contact email and LinkedIn links point to the owner’s provided profiles.
- The site uses system fonts and makes no external font requests.
- GitHub Pages serves the published site over HTTPS once its certificate is provisioned. Do not mix `http://` assets into the site.
- Firebase Hosting serves deployed sites over HTTPS. Keep Firebase credentials and local project configuration out of the public repository.

## Structure

```text
.
├── index.html
├── styles.css
├── script.js
├── firebase.json
├── .nojekyll
├── README.md
└── assets/
    └── favicon.svg
```
