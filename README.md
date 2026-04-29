# Joy Buolamwini: Underrepresented Innovators

Final project website for INFO-I 101 at Indiana University Luddy School. A profile of Dr. Joy Buolamwini, the team behind the project, and documentation of how we built it.

**Team:** Bruno David, Ethan Pairitz, Nathanael Heathman

## Pages

- `index.html`, landing page (Innovator profile)
- `innovator.html`, same content as `index.html` (kept for the original `innovator.html` URL)
- `team.html`, the team
- `process.html`, feedback instrument, summary, visualizations, revisions, presentation, group reflection

## Deploying to GitHub Pages

1. Push this folder to a GitHub repo.
2. In repo Settings → Pages, set the source to the `main` branch root (or `/docs` if you put files there).
3. The site will be live at `https://<username>.github.io/<repo-name>/`.
4. The landing page is `index.html`, so the URL works without specifying a file.

## File structure

```
.
├── index.html               (landing page = Innovator)
├── innovator.html
├── team.html
├── process.html
├── css/
│   ├── project.css          (shared across all pages)
│   └── bootstrap-grid.min.css
├── images/
│   ├── bruno.jpg, ethan.jpg, nathanael.jpg
│   ├── joy-portrait.jpg, joy-mask.jpg, joy-binary.jpg
│   ├── unmasking-ai.jpg
│   └── charts/              (W11 visualizations)
└── slides/
    ├── presentation.pdf     (downloadable + embedded)
    └── slide-01.jpg ... slide-12.jpg
```

## Notes

- All styling is in `css/project.css`. No inline styles are used.
- The Bootstrap grid is included locally for reliability. Google Fonts are loaded from the CDN; the site falls back to system serif/sans if those don't load.
- All images have descriptive `alt` text.
- The site is fully responsive down to a 360px viewport.
