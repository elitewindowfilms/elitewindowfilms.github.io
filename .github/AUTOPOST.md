# Daily auto-posting

A daily scheduled task adds one new post to `_posts/` (GitHub Pages) and one to `neocities/_posts/` (Neocities) at about 6:47 AM Dubai time.

- It only adds new files in those two folders.
- Neocities deploys through `.github/workflows/neocities.yml` and needs the `NEOCITIES_API_TOKEN` repository secret.
