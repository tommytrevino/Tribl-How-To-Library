# Tribl CRM — How-To Library

A single-page video help center for Tribl CRM, embedding Loom walkthroughs.
Designed to be loaded inside a GoHighLevel **custom menu link** (iframe).

## Adding a new video

1. Open `index.html` and find the `VIDEOS` array near the top of the `<script>` block.
2. Copy an existing entry and update it:
   - `id` — the part of the Loom share link after `/share/`
     (e.g. `https://www.loom.com/share/ABC123` → `ABC123`)
   - `title`, `desc`, `duration` — displayed on the card
   - `category` — cards are grouped by this; add new categories to `CATEGORY_ORDER` to control ordering
   - `keywords` — extra search terms, not displayed
3. (Optional) For an animated thumbnail, add the video's thumbnail URL to the `THUMBS`
   map at the bottom of the script. Get it by opening
   `https://www.loom.com/v1/oembed?url=https://www.loom.com/share/<id>`
   and copying `thumbnail_url`. Without it, the card shows a plain placeholder.
4. Commit and push — Vercel redeploys automatically.

> Make sure the Loom video's share setting is **"Anyone with the link can view."**

## Deploying

- Push this repo to GitHub, then import it in [Vercel](https://vercel.com/new)
  (framework preset: **Other**, no build command, output directory: root).
- Vercel serves static files without an `X-Frame-Options` header, so the page
  can be iframed by GoHighLevel.

## Hooking into GoHighLevel

Agency Settings → **Custom Menu Links** → add a link pointing at the deployed
Vercel URL, set it to open **inside the CRM (iframe)**.
