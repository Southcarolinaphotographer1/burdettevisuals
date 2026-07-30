# Burdette Visuals — Netlify deploy folder

This folder is the complete, self-contained website. Nothing needs to be built or compiled.

## Contents
- `index.html` — Home
- `services/index.html` — Services
- `work/index.html` — Work (film reel + photo galleries)
- `about/index.html` — About
- `contact/index.html` — Contact (Netlify form)
- `thanks/index.html` — Form confirmation page
- `404.html` — Not-found page
- `uploads/` — all photos + `hero.mp4` homepage video
- `robots.txt`, `sitemap.xml`, `netlify.toml`

## Deploy (drag & drop, no account setup beyond signup)
1. Go to app.netlify.com and sign up / log in.
2. Click **Sites** → drag this entire folder onto the drop area.
3. It goes live in ~30 seconds at a temporary address like `random-name-123.netlify.app`.
4. Site configuration → **Change site name** to `burdettevisuals` for a cleaner temp URL.

## Contact form
The form uses Netlify Forms — it works automatically on deploy, no code needed.
Submissions appear under **Forms** in the Netlify dashboard. Turn on email
notifications: Site configuration → Forms → Form notifications → add
`burdettevisuals@gmail.com`.

## Connecting burdettevisuals.com (currently at Squarespace)
Easiest, keeps the domain registered at Squarespace:
1. Netlify → Domain management → **Add a domain** → `burdettevisuals.com`.
2. Netlify shows DNS records. In Squarespace: Settings → Domains → your domain →
   **DNS Settings** (or "Advanced/Custom records").
3. Delete the existing A records and the `www` CNAME that point to Squarespace, then add:
   - `A` record, host `@`, value `75.2.60.5`
   - `CNAME` record, host `www`, value `<your-site>.netlify.app`
4. Back in Netlify, click **Verify DNS configuration**, then enable HTTPS
   (Domain management → HTTPS → Verify / Provision certificate).
5. DNS changes take 15 minutes to a few hours. Netlify's dashboard will say
   "Netlify DNS" / "External DNS – configured" when it's live.

Note: pointing the domain at Netlify takes it off the Squarespace site. Keep your
Squarespace wedding site on its own subdomain or separate domain — it is linked from
the nav as an external link and is unaffected.

## Updating photos later
Replace or add files in `uploads/`, update the matching `<img src>` in the page HTML,
and re-drag the folder onto Netlify. Or connect a GitHub repo for automatic deploys.
