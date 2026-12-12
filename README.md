# APEXEDITOR — website

Static landing page for **APEXEDITOR**, a local Windows toolkit for Apex Legends.

- **Live site:** https://apexeditor.pages.dev/ (backup: https://kerubim-code.github.io/)
- **App repo:** https://github.com/kerubim-code/Apexeditor
- **Downloads:** https://github.com/kerubim-code/Apexeditor/releases

## Stack

Plain HTML5, CSS and vanilla JavaScript. No build step, no package manager, no framework.
Fonts are loaded from Google Fonts (Rajdhani + Inter) with system fallbacks.

## Structure

```
.
├── index.html              # Landing page (all sections)
├── 404.html                # Custom 404 page
├── robots.txt
├── sitemap.xml
├── .nojekyll               # Tells GitHub Pages to skip Jekyll
├── .github/                # (optional) future workflows
└── assets
    ├── css/style.css       # All styles; design tokens live in :root
    ├── js/main.js          # Mobile nav, sticky header, reveal animations
    └── img
        ├── screenshot.jpg  # App screenshot used in the hero
        ├── app-icon.jpg    # App icon used in the download panel
        ├── logo.svg        # Brand mark
        ├── favicon.svg
        └── favicon.ico
```

## Local preview

No dependencies needed. Either open `index.html` directly, or serve the folder:

```powershell
cd "C:\Users\ketupatkepat\Desktop\Apexeditor\WEBsit"
python -m http.server 8080
```

Then open http://localhost:8080.

## Editing

- **Colors, fonts, spacing:** `assets/css/style.css` → `:root` tokens at the top.
- **Copy:** `index.html`. Sections are commented (`HERO`, `FEATURES`, `HOW`, `DOWNLOAD`, `FAQ`).
- **Screenshot:** replace `assets/img/screenshot.jpg` (currently 1920 × 1034).
- **Download link:** points to the latest release asset
  `https://github.com/kerubim-code/Apexeditor/releases/latest/download/APEXeditorv2.exe`.
  It appears in the header, the hero and the download section — update all three if the
  asset name changes.
- **Version details:** v2.1, 8.3 MB, Nov 2026 appear in the hero, download panel, FAQ and
  the JSON-LD block in `<head>`. Keep them in sync when releasing.
- **SEO URLs:** canonical, Open Graph, Twitter, sitemap and robots currently use
  `https://apexeditor.pages.dev/`. Update them all if a custom domain is added.
- **Cache busting:** CSS is linked as `style.css?v=2`. Bump that number after editing
  the stylesheet so returning visitors get the new file immediately.

## Deployment

The site is deployed on **Cloudflare Pages** (primary) and **GitHub Pages** (backup), both
from the `main` branch, repository root.

### Cloudflare Pages (primary)

- Live URL: <https://apexeditor.pages.dev>
- Cloudflare Dashboard → **Workers & Pages** → project **apexeditor** (account
  `18fd5d8f6828ab913cc12fe01f207d3d`).
- Connected to GitHub repo `kerubim-code/kerubim-code.github.io`, branch `main`,
  framework preset **None**, build command **empty**, output directory **`/`**.
- Every push to `main` triggers an automatic build and deploy (about one minute).
  Other branches and pull requests get their own preview URLs.

### GitHub Pages (backup)

1. Push to `main`.
2. GitHub → repo **Settings → Pages** → Source: **Deploy from a branch** → `main` / `(root)`.
3. Every push rebuilds the site automatically. No Actions workflow required.

The `.nojekyll` file keeps GitHub Pages from running Jekyll, so files and folders starting
with an underscore are served as-is.

## Custom domain (apexeditor.com)

> **Status (Dec 12, 2026):** `apexeditor.com` is **not** linked to this project. The domain
> is listed for sale by a third party (NameMaxi) and currently resolves to their sales page.
> Do not add a `CNAME` file until the domain is actually owned.

When the domain is yours:

1. In the registrar's DNS panel, create these records:

   | Type  | Name  | Value                  |
   |-------|-------|------------------------|
   | A     | `@`   | `185.199.108.153`      |
   | A     | `@`   | `185.199.109.153`      |
   | A     | `@`   | `185.199.110.153`      |
   | A     | `@`   | `185.199.111.153`      |
   | CNAME | `www` | `kerubim-code.github.io.` |

2. Add a file named `CNAME` at the repository root containing exactly:

   ```
   apexeditor.com
   ```

3. GitHub → **Settings → Pages → Custom domain** → enter `apexeditor.com` → **Save**.
   Wait for the DNS check, then enable **Enforce HTTPS**.
4. Update canonical, Open Graph/Twitter URLs, `sitemap.xml` and `robots.txt`.

## Notes

- The current release, **v2.1**, removed the Spotify player and the image overlay.
  The site only advertises features present in v2.1; older builds remain on the
  releases page.
- The app icon (`assets/img/app-icon.jpg`) is the avatar shipped with the app.
- Social links: [Discord](https://discord.gg/vqRvCprmD8),
  [TikTok](https://www.tiktok.com/@kerubimm_), [GitHub](https://github.com/kerubim-code).

## Disclaimer

Community project. Not affiliated with or endorsed by Respawn Entertainment or Electronic
Arts. Apex Legends and related marks belong to their respective owners.
