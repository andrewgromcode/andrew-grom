# Andrew Grom — Landing Page

Static one-page landing site. No build step required.

## Deploy to Vercel

```bash
npm i -g vercel
vercel
```

Or connect this folder as a Git repo in the Vercel dashboard and deploy —
Vercel will detect it as a static site automatically (no framework, no build command needed).

## Local preview

```bash
npx serve .
```

## Notes

- The three "Selected Work" project covers are placeholder blocks (see `#work-nordwind`,
  `#work-pulse`, `#work-kiosk` in `index.html`). Replace them with real project images:
  swap the `<div>` for an `<img src="images/your-photo.jpg" ...>` or set the div's
  `background-image`.
- Accent color, ticker, and availability badge are hardcoded (previously editable props
  in the design tool). Edit the `--accent` value on `#top` and the relevant sections in
  `index.html` directly to change them.
