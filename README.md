# 3Klicks Photobooth

Bay Area's premier luxury photobooth rental website.

## No Build Required

This is a static site — no Node.js, no npm, no build step.

Just upload the entire folder to any static host:

- **GitHub Pages**: Push to a repo, enable Pages in Settings → pick `main` branch
- **Netlify**: Drag and drop this folder at [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel**: `vercel deploy` or connect the repo
- **Local preview**: Open `index.html` in your browser

## Structure

```
├── index.html       ← The entire site (single file, React via CDN)
├── images/          ← All photos (PNG)
│   ├── 3Klicks.png
│   ├── 3Klicks1.png
│   ├── 3klicks2.png
│   ├── ...
└── README.md
```
