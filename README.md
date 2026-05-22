# WE Downloader — Web Version

Browser-based Wallpaper Engine Workshop previewer. Fetches item metadata and preview images via the Steam public API.

## Features

- Paste any number of Steam Workshop URLs or raw IDs
- Live preview cards with thumbnail, title, creator, and item ID
- **Open in Steam** — launches the Steam client directly to the item
- **Copy SteamCMD** — copies a ready-to-run download command
- **Copy Link** — copies the Workshop page URL
- Bulk actions for multiple items at once
- Steam API status indicator

## Deploy to Vercel

### Option A — Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option B — Vercel Dashboard (drag & drop)
1. Go to https://vercel.com/new
2. Click **"Import"** → choose **"Deploy without a Git repository"**
3. Drag this entire folder in and click **Deploy**

### Option C — GitHub
1. Push this folder to a GitHub repo
2. Import the repo at https://vercel.com/new
3. Vercel auto-detects the static site — click **Deploy**

## Local Development

```bash
npm install
npm run dev
# → opens on http://localhost:3000
```

## How it works

1. You paste Steam Workshop links or IDs into the text area
2. The app calls `https://api.steampowered.com/ISteamRemoteStorage/GetPublishedFileDetails/v1/` (public, no API key needed) to fetch title, creator, and preview image for all items in one batch request
3. Preview cards are rendered instantly
4. **Open in Steam** fires a `steam://` protocol URL to launch the Steam client
5. **Copy SteamCMD** gives you a command like:
   ```
   steamcmd +login anonymous +workshop_download_item 431960 <ID> +quit
   ```
   Run this in a terminal with SteamCMD installed to download the actual wallpaper files

## Project Structure

```
wewd-vercel/
├── public/
│   └── index.html      ← entire app (single file, no framework)
├── vercel.json         ← routing + headers config
├── package.json        ← project metadata + dev script
└── README.md
```
