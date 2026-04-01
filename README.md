# Signal Link — URL Shortener

A branded link shortener built for Signal Academy. Deployed on Vercel in under 2 minutes.

## Deploy to Vercel (free)

### Option 1 — Drag & Drop (easiest)
1. Go to [vercel.com](https://vercel.com) and create a free account
2. From your dashboard, click **Add New → Project**
3. Click **"Import from your computer"** or drag this folder in
4. Click **Deploy** — done!

### Option 2 — Via GitHub
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → **Add New → Project**
3. Connect your GitHub and select the repo
4. Click **Deploy**

Your live URL will be something like: `https://signal-link.vercel.app`

## Customize
- Edit `public/index.html` to change the name, colors, or branding
- The API is in `api/shorten.js` — no changes needed

## File Structure
```
link-shortener/
├── api/
│   └── shorten.js      ← serverless function (proxies TinyURL)
├── public/
│   └── index.html      ← frontend
└── vercel.json         ← routing config
```
