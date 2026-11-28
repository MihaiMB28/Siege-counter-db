SIEGE COUNTER DB — Installable web app project

Included:
- Defense database and searchable defense/counter records
- Three-monster picker with starter monster name catalog
- Add/edit/delete counters, win-loss tracking
- JSON backup and restore
- Monster catalog import from JSON or CSV (including optional image URL)
- Offline caching via service worker

INSTALL/DEPLOY
This is a PWA, so it must be served from HTTPS or localhost for installation and offline caching. It cannot be installed by simply opening index.html from a file manager.

Quick hosting:
1. Upload the contents of this folder to a static hosting provider (for example GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the hosted HTTPS URL on Android Chrome.
3. Use Chrome menu > Install app / Add to Home screen.
4. Open it from your home screen. After the first successful load, it can work offline.

The app stores records in browser localStorage. Back up regularly using the Backup button.
Monster icons are placeholders/initials until an icon catalog is imported. A CSV should have columns:
name,image
Monster Name,https://example.com/image.png

JSON catalog example:
{
  "monsters": [
    {"name":"Monster Name","image":"https://example.com/icon.png"},
    {"name":"Another Monster","image":""}
  ]
}
