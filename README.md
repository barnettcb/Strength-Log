# Strength Log

A phone-first, static strength-training tracker designed for GitHub Pages and iPhone Safari.

## Files

- `index.html` — complete app (HTML, CSS, and JavaScript)
- `manifest.webmanifest` — Home Screen metadata
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — app icons

## Publish with GitHub Pages

1. Create a new GitHub repository, such as `Strength-Log`.
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`, then save.
6. Open the GitHub Pages URL in Safari on the iPhone.
7. Tap **Share → Add to Home Screen**.

## Data storage

Workout data is stored in Safari's `localStorage` on the current device/browser. Use **Settings → Export backup** periodically. Importing a backup replaces the current device data.

## Starter program

The app includes two full-body workouts, with optional finishers. The program can be edited inside the app under **Settings**.
