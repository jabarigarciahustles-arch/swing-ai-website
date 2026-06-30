# Swing AI — Marketing Site

One-page static site for Swing AI, the AI swing-analysis app.

**Live:** https://swing-ai-website-seven.vercel.app

## Files

- `index.html` — landing page (Quiet Fairway design)
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Edit before launch

In `index.html`, replace the two placeholder store URLs at the top of the
inline `<script>` once the App Store / Google Play listings are live:

```js
const APP_STORE_URL  = "https://apps.apple.com/app/swing-ai/id0000000000";
const PLAY_STORE_URL = "https://play.google.com/store/apps/details?id=com.swingai.app";
```

Also update contact emails (`legal@swingai.app`, `privacy@swingai.app`) and
the governing-law jurisdiction in `terms.html` § 13 if needed.

## Deploy

Already linked to Vercel. To redeploy after changes:

```bash
vercel --prod
```
