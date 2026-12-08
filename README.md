# Social Media Bridge — public website

Static, Portuguese-language project website for GitHub Pages. This directory is
the public publication boundary: it contains no application source, credentials,
database, private account data, forms, analytics, external fonts or network calls
to the local bridge. The only JavaScript switches presentation tabs.

## Preview

From this directory, using the Windows Python install manager:

```powershell
py -V:3.13 -m http.server 8780 --bind 127.0.0.1
```

Open `http://127.0.0.1:8780/`. Verify desktop and mobile layouts and the provider
tabs, including arrow-key navigation. Both policy pages are standalone documents.
No frontend build or package installation is required.

## Publication

Publish this directory alone to the public `Baldros/social-media-bridge-site`
repository. Configure GitHub Pages to use `main`, directory `/`. Expected URL:
`https://baldros.github.io/social-media-bridge-site/`.

Keep the application repository private. Do not copy its `.env`, Git history,
artifacts, SQLite database, application files or account-specific evidence.
Review the exact staged file list before every public deployment.

The website describes implemented capabilities separately from account access.
Update provider status and privacy information when the real integration changes.
TikTok sandbox configuration is pending; the website does not imply production
approval. Its real public URLs can be used for the app's website, terms and
privacy fields after publication. Production may require ownership verification.

The SVG bridge mark is an original code-native asset, unrelated to platform logos.
`assets/app-icon.png` is its 1024×1024 raster counterpart for developer portals.
