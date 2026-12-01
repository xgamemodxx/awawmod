# PLAYVAULT — Netlify-only Game Download Hub

This version removes Supabase. It uses:
- React + Vite for the website and admin UI
- Netlify Functions for the API and password-protected admin actions
- Netlify Blobs for persistent game records and cover images

When you publish a game in the admin panel, the homepage reads the updated data from the serverless API. No manual redeploy is needed for each game.

## 1. Requirements
- Node.js 20+
- Netlify account
- A GitHub repository (recommended for deployment)

## 2. Configure secrets in Netlify
In your Netlify site: **Site configuration → Environment variables**, add:

- `ADMIN_PASSWORD` — a long, unique password for your admin panel.
- `SESSION_SECRET` — a random secret of at least 32 characters. Generate one locally with:
  `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`

Do not put either secret in frontend code, commit them to GitHub, or prefix them with `VITE_`.

Netlify Blobs is enabled automatically for deployed Netlify Functions. No separate database account is needed.

## 3. Deploy to Netlify
1. Extract this ZIP.
2. Push the folder contents to a GitHub repository.
3. In Netlify select **Add new site → Import an existing project** and choose the repository.
4. Build command: `npm run build`
5. Publish directory: `dist`
6. Functions directory: `netlify/functions` (already configured in `netlify.toml`).
7. Add the two environment variables above.
8. Deploy the site.

## 4. Run locally
```bash
npm install
```
For local Netlify Functions/Blobs development, link the project to your Netlify site:
```bash
npx netlify login
npx netlify link
npm run dev
```
Set `ADMIN_PASSWORD` and `SESSION_SECRET` in the linked site's environment variables or in a local `.env` file that is NOT committed to Git. `netlify dev` runs the app and functions together.

## 5. Use the admin panel
1. Open your deployed website.
2. Click **Admin**.
3. Enter the `ADMIN_PASSWORD` you configured in Netlify.
4. Add a game title, description, category, cover image and download URL.
5. Tick **Publish on homepage** and save.

You can edit, delete, publish and unpublish games from the dashboard. Public visitors only receive published games.

## Security notes
- Admin sessions use a signed, HttpOnly, SameSite=Strict cookie.
- Keep `ADMIN_PASSWORD` and `SESSION_SECRET` private and strong.
- Netlify Functions enforce admin checks for all write operations.
- Cover uploads accept JPG, PNG, WEBP and GIF up to 5MB.
- Use download links you own or are authorized to distribute. Prefer official developer/publisher sources and respect game licenses.
- This starter has a single shared admin password. For multiple admins, audit logs, password reset and advanced role management, use a dedicated identity provider.
- Netlify Blobs provides persistence but is not a relational database. This project is suitable for a small curated game catalog; larger catalogs may benefit from a dedicated database later.
