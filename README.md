# 每日靈修

GitHub Pages-ready static site for the daily Cantonese devotional.

## Publish on GitHub Pages

These steps assume the GitHub username is `gong2jesus` and the repository is named `daily`. The resulting site URL would be:

https://gong2jesus.github.io/daily/

1. Create a public GitHub repository named `daily` under the `gong2jesus` account.
2. Upload these files to the repository root: `index.html`, `ahdon.png`, `.nojekyll`, and `README.md`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. Wait for GitHub Pages to finish publishing, then open https://gong2jesus.github.io/daily/

## Updating future devotionals

This version contains the approved entries for 2026-12-11 to 2026-12-18. The page selects the entry by Hong Kong date and keeps showing 2026-12-18 after that date.

For a future batch, replace the entries in `index.html` (both the static default entry in the HTML and the `ENTRIES` data in the script), then commit/push or upload the updated `index.html` to GitHub. Keep `ahdon.png` and `.nojekyll` in the repository root.
