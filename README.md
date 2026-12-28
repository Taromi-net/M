# Mahdi Taromi — Personal website

Independent, static, multilingual personal portfolio.

## Live URL

https://taromi-net.github.io/M/

## Languages

Persian, English, Spanish, Arabic, Simplified Chinese, Portuguese, French, Russian, German and Turkish.

Use the language selector in the navigation. The selected language is preserved in the URL as `?lang=xx` and in local browser storage.

## Files

- `index.html`: the complete website (HTML, CSS and JavaScript in one file).
- `1.png`, `2.png`, `3.png`, `4.png`, `About Me.png`, `8kJH0IL_eyfTg-e4TZb4ydXk-_8-mJCME4huQner65jcnglzaQ.png`: visual assets supplied in this repository.
- `1958_aston_martin_dbr1.glb`: locally hosted 3D model, requested only when the visitor activates the viewer.
- `.github/workflows/pages.yml`: deploys the repository root to GitHub Pages on every push to `main`.

## Publish

In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow deploys the site automatically.

No server, database, Flask application or paid runtime service is required. The 3D viewer library is fetched from a pinned CDN version only after the visitor asks to load the model; the GLB itself is served from this repository.

## Contact

Public professional contact routes are embedded in `index.html`: email, WhatsApp, Telegram, Instagram, X, LinkedIn and GitHub.
