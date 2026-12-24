# hungmanhdev.me

Personal portfolio of Nguyen Manh Hung (Nguyễn Mạnh Hùng), AI engineer: multi-agent LLM applications and flow-matching generative models.

Live site: https://hungmanhdev.me

## Features

- Profile header with links to GitHub and the bachelor thesis repository
- About section, six project cards (each links to its GitHub repo) and a skills overview
- Responsive layout with automatic light and dark colour schemes (`prefers-color-scheme`)
- Page title, description and Open Graph metadata for link previews

## Tech stack

- A single static `index.html` with inline CSS (no JavaScript, no build step, no dependencies)
- Hosted on GitHub Pages with the custom domain `hungmanhdev.me` (set in `CNAME`)

## Getting started

Nothing to install. Open `index.html` in a browser, or serve the folder locally:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Pushing to `main` publishes the site through GitHub Pages. The `CNAME` file points the Pages site at `hungmanhdev.me`; do not remove it.

## Project structure

```
index.html   the whole site (markup and styles)
CNAME        custom domain for GitHub Pages
```

## License

All rights reserved. The site content (text, profile information) belongs to the author.
