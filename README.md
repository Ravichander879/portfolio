# Ravichander Venkatareddygari — Portfolio (Cloudflare Deployment Bundle)

This folder (`portfolio-site/`) packages the standalone static portfolio cleanly for **Cloudflare Workers Static Assets** or **Cloudflare Pages**, completely separate from the Velora Interiors files in the parent directory.

## Structure

- `wrangler.jsonc` — Cloudflare Workers Static Assets configuration (`assets.directory = "./public"`)
- `package.json` — Convenience npm scripts (`dev`, `deploy`, `deploy:pages`)
- `public/index.html` — Main static portfolio page
- `public/404.html` — Custom 404 fallback page
- `public/_headers` — Security and cache-control response headers
- `public/_redirects` — Clean `/portfolio` & `/portfolio.html` -> `/` redirects
- `public/robots.txt` — Search crawler directive

---

## Option 1: Deploy with Cloudflare Workers + Static Assets (Recommended CLI)

From inside `portfolio-site/`:

```bash
npx wrangler login
npx wrangler deploy
```

Preview locally before deploying:

```bash
npx wrangler dev
```

---

## Option 2: Direct Upload via Cloudflare Dashboard (No CLI Required)

1. Sign in to the **Cloudflare Dashboard** -> **Workers & Pages**.
2. Click **Create** -> **Pages** -> **Direct Upload**.
3. Upload the `portfolio-site/public` folder directly and deploy.

---

## Option 3: Connect a Git Repository (Cloudflare Git CI/CD)

Push `portfolio-site/` (either as its own repository or inside this repo):

- **Cloudflare Workers Builds**: Set Root Directory to `portfolio-site` (if in a subfolder) and Deploy Command to `npx wrangler deploy`.
- **Cloudflare Pages**: Leave **Build command** blank and set **Build output directory** to `portfolio-site/public` (or `public` if `portfolio-site` is the repository root).
