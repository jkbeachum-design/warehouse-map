# Warehouse Map

An interactive warehouse mapping tool to help locate and identify items by ID.
Live site: [https://map.jkbeachum.com](https://map.jkbeachum.com)

## Features

- Search for locations by ID (case-insensitive; e.g. `rw-pr01`)
- Press **Enter** or tap **Find** to search
- Tap a location to highlight it and copy a Markdown map link
- Deep links with `?target=ID` open the map zoomed on that location
- Pinch, drag, double-tap, and mouse-wheel zoom/pan the map only (not the page)
- **+**, **−**, and **Fit** controls for touch devices
- Readable ID labels on every location

## How to Use

1. Enter an item ID in the search box
2. Tap **Find** or press **Enter**
3. The location is highlighted and the map animates to center on it
4. Tap a location on the map to select it and copy  
   `[WAREHOUSE LOCATION MAP](https://map.jkbeachum.com/?target=ID)`
5. Pinch to zoom, drag to pan, double-tap to zoom in, or use **+** / **−** / **Fit**
6. Tap **Clear** to reset the search and fit the map

### Deep links

Open `https://map.jkbeachum.com/?target=RW-PR01` (any location ID) to jump straight to that spot.

### Local-only tools

The **Update Map Links** button is shown only when the page is served from `localhost` or a private LAN IP. It is hidden on the public GitHub Pages site.

## Files

- `index.html` — Main webpage (search, zoom/pan, selection)
- `warehouse.svg` — SVG map of the warehouse layout
- `favicon.svg` / `apple-touch-icon.png` — Icons
- `link_bot.py` — Optional Homebox helper (reads `HOMEBOX_API_TOKEN` from the environment)

## Deployment

This project is deployed to `map.jkbeachum.com` via GitHub Pages.

## Local Development

Serve the folder over HTTP (required for loading `warehouse.svg`):

```bash
python3 -m http.server 8085
```

Or with Docker:

```bash
docker compose up
```

Then open `http://localhost:8085`.

For `link_bot.py`:

```bash
export HOMEBOX_API_TOKEN="your-token"
export HOMEBOX_URL="http://localhost:7745"   # optional
python3 link_bot.py
```
