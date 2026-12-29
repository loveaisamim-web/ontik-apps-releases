# ONTIK Apps — website

Live site: https://ontik-apps.samimlab.workers.dev

This `website/` folder lives inside the existing
`loveaisamim-web/ontik-apps-releases` repository — no new repository,
no new website, same link. Cloudflare is connected to that repository
(Workers Builds, root directory `website`), so **every push to `main`
deploys the site by itself**. No zip upload, ever again.

## Files

- `public/index.html` — the page (design + logic, one file)
- `public/apps.json` — the known apps: name, description, features, logo
- `wrangler.jsonc` — tells Cloudflare: Worker name `ontik-apps`,
  serve the `public` folder as static assets

## How apps update by themselves

The page reads the GitHub Releases of this same repository
(`loveaisamim-web/ontik-apps-releases`, set as `releaseRepo` in
`public/apps.json`) every time someone opens the site.

- **New version of a known app** — publish a Release with tag
  `<app-id>-v<version>` (example: `namora-v11.0`) and the APK attached.
  The card's version, size, date and Download button update by themselves.
- **Brand-new app** — publish a Release with tag `<app-id>-v<version>`
  (example: `proxify-v18.0`) and the APK attached. A card is created by
  itself: name from the tag, version/size/date from the Release,
  Download straight to the APK.
  - Attach a `logo.png` to the Release and the card shows that logo.
    Without it, a clean general icon is shown.
  - The first line of the Release notes becomes the card's short text.
- To give a new app a proper description, features and category later,
  add it to `public/apps.json` and push — the site redeploys by itself.

## One-time setup (already done once, kept here for reference)

1. Upload this `website/` folder into the existing
   `ontik-apps-releases` repository on GitHub.
2. Cloudflare dashboard → Workers & Pages → `ontik-apps` →
   Settings → Builds → Connect → choose that same repository.
3. Root directory: `website` · Branch: `main` ·
   Build command: *(empty)* · Deploy command: `npx wrangler deploy`
4. Done. From then on, GitHub changes deploy automatically.

Auto deploy check: 2026-12-30 04:43
