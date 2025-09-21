# Sydney Harbour Baths Map

A tiny static Leaflet map that pins harbour baths and tidal pools around Sydney Harbour.

## Files
- `index.html` – the map page
- `sydney_harbour_baths.geojson` – locations and metadata

## Run locally
Just open `index.html` in a browser. If your browser blocks `fetch` from local files, run a static server, e.g.:

### Python 3
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Node (http-server)
```bash
npx http-server . -p 8000
```

## Deploy to GitHub Pages
1. Create a new repo and commit these two files.
2. In GitHub: **Settings → Pages → Build and deployment → Source = Deploy from a branch**.
3. Select the default branch (e.g. `main`), and the `/root` folder. Save.
4. Your map will be live at `https://<your-username>.github.io/<repo-name>/`

## Customize
Edit the coordinates or metadata in `sydney_harbour_baths.geojson` and push changes.
