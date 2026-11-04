# OK4ROO Portfolio

This is a dependency-free static site. Upload the contents of this folder as-is; no build command, package install, or server configuration is needed.

## GitHub Pages deployment

1. Create a GitHub repository and upload every file in this folder, including `assets/`, `CNAME`, and `.nojekyll`.
2. In **Settings → Pages**, deploy from the branch containing `index.html` (usually `main`) and choose the repository root.
3. If you use the included custom domain, set it to `ok4roo.online` in GitHub Pages and configure its DNS records with your domain provider.

For local checking, serve the folder with any static server, for example:

```powershell
python -m http.server 4173
```

Project videos use their YouTube or Vimeo embed URLs. A video that has been deleted or has embedding disabled on its host cannot play as a thumbnail preview; replace it with an embeddable public link.
