# 📚 My Reading Log

A personal book tracking website with filtering by genre, theme, country, language, page count, and ratings.

## Quick Start

```bash
# Install dependencies
npm install

# Run locally
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

## Deploy to Vercel (free)

The fastest way to get a live URL:

```bash
# Install Vercel CLI if you don't have it
npm install -g vercel

# Deploy (follow the prompts)
vercel
```

That's it — you'll get a live URL like `reading-log-abc123.vercel.app`.

To use a custom domain later, run `vercel domains add yourdomain.com`.

## Other Deploy Options

### Netlify
```bash
npm run build
npx netlify deploy --prod --dir=dist
```

### GitHub Pages
1. Push this repo to GitHub
2. Go to Settings → Pages → Source: GitHub Actions
3. Add a Vite deploy workflow

## Project Structure

```
reading-log/
├── index.html          # HTML entry point
├── package.json        # Dependencies & scripts
├── vite.config.js      # Vite configuration
└── src/
    ├── main.jsx        # React mount point
    └── App.jsx         # The entire app (all 74 books + UI)
```
