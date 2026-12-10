# My Money OS

Personal finance tracker that runs in the browser and installs like an app.

## Publish on GitHub Pages

1. Create a new repository on GitHub (Pages on a free account needs a public repository).
2. Upload all files in this folder to the repository root (`index.html` must be at the top level).
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, open `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone or computer

- **Android / Chrome / Edge:** open the link, then tap **Install app** in Settings (or the browser menu → *Install app* / *Add to Home screen*).
- **iPhone (Safari):** open the link, tap Share → **Add to Home Screen**.
- **Desktop Chrome / Edge:** click the install icon in the address bar.

## Updating the app

Replace the changed files in the repository, and increase `CACHE_NAME` in `sw.js` (for example `my-money-os-v3`) so installed copies pick up the update.

## Data and privacy

- Your data is stored in the browser on each device. Download a backup from Settings regularly.
- Cloud sync and Gemini keys are entered in the app and stored only in your browser. Never commit backup files, Firebase configs, or API keys to the repository.
