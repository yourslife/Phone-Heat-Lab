# Phone Heat Lab

An interactive 3D smartphone thermal-stress animation for GitHub Pages.

## Included phone models
- Xiaomi Redmi 13C
- iPhone 17 Pro
- OnePlus 12
- Samsung Galaxy S26 Ultra
- Samsung Galaxy Z Fold8

## Run locally
Because the 3D models are loaded as files, run this folder through a local web server (not by double-clicking `index.html`). For example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html`, `README.md`, and the complete `models` folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

The page uses Three.js from jsDelivr CDN, so visitors need an internet connection.

## Note
This is a visual/cartoon experiment, not a physical temperature model or safety tool. The 120 °C explosion is fictional.
