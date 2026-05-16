# Blood Bowl Tracker

A personal Progressive Web App (PWA) for tracking a Blood Bowl miniatures collection. Browse the initial 219-item 2nd Edition catalog by faction, but the calatog will be extended by adding new editions and their collections, mark what you own (with quantities), wishlist, or damaged, and replace thumbnails with your own photos. Works offline. Each device keeps its own private data — nothing is synced or shared.

## Live site

After deployment, the app lives at the URL provided by your hosting platform (e.g. `https://your-site.netlify.app`). Open that URL on any device, and in Chrome's menu pick "Install app" / "Add to Home screen" to get a real app icon.

## Project structure

```
.
├── index.html              # the application (HTML + CSS + JS in one file)
├── manifest.json           # PWA manifest (name, icons, install behavior)
├── service-worker.js       # offline cache for static assets
├── catalog_seed.json       # starter catalog (219 items, 17 factions)
├── pitch.jpg               # background field image used behind every miniature
├── thumbnails/             # 217 PNG thumbnails referenced by catalog_seed.json
└── icons/                  # PWA icons (192, 512, maskable, apple-touch, favicon)
```

Everything is plain HTML / JS / static files. No build step, no dependencies, no server-side code.

## How user data works

- Tracking marks (owned, quantity, wishlist, damaged) live in **`localStorage`** on each device.
- Catalog edits are stored as a **delta** in localStorage: `bbtracker_deletions_v3` (IDs hidden from the seed catalog) and `bbtracker_additions_v3` (custom items the user added). The seed catalog itself is read-only — when a new version is deployed, deltas re-apply on top of the new seed automatically.
- Replaced/added thumbnails live in **IndexedDB** (object store `images`, keyed by item ID) as JPEG blobs, downscaled to 800×800 max.

This means each device has its own private state and nothing transmits anywhere. The export/import feature in Settings is the only way to move data between devices.

## Deploy: Netlify connected to GitHub (recommended)

1. Push this folder to a new GitHub repository
2. In Netlify: **Add new site → Import an existing project → Deploy with GitHub → pick the repo**
3. No build command needed; publish directory is the repo root
4. Netlify gives you a `*.netlify.app` URL within ~30 seconds
5. Every push to `main` automatically redeploys

## Updating the seed catalog

Edit `catalog_seed.json` and push. Bump `CACHE_VERSION` in `service-worker.js` (e.g. `bbtracker-v3-2026-05-11`) so devices fetch fresh files instead of using stale caches.

When users open the updated app, their personal customizations (additions, deletions, tracking marks, custom images) are preserved on top of the new seed.

## Schema notes

Each catalog item has:

- `id` — stable string ID, never reused
- `faction`, `faction_order` — grouping
- `item_order` — display order within faction
- `item_code`, `name_role`, `sculptor`, `citadel_id`, `game_edition`, `cross_faction`
- `thumbnail_file` — relative path to the PNG (e.g. `thumbnails/01_001_Elves_2001_01_Linesman.png`)
- `is_custom` — present and `true` for user-added items only

## Browser support

Modern Chromium (Chrome, Edge, Opera, Brave), Firefox, and Safari — desktop and mobile. PWA install works best in Chromium browsers.
