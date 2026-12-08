# Portfolio site

A static site with no build step. To view it on your computer:

1. Open a terminal in this folder.
2. Run `python -m http.server`.
3. Open http://localhost:8000 in a browser.

## Edit content
- **Projects:** edit `data.json` → `projects`. Use `links` to connect projects; links work in both directions. Connected projects show on each project page and in the Atlas graph. Put image URLs in `images`.
- **Repository (mind map):** add, link and drag cards on the page. Changes save in the browser (localStorage). Use **Export** to save the content as a JSON file.
- **Remote add:** put a `{"repository":[...]}` JSON file at a public raw URL (for example, a GitHub Gist). Open the site with `?feed=<raw URL>`. The browser remembers the feed. Edit that file from any device.
- **Fonts:** put these files in `fonts/`: `OverusedGrotesk-VF.woff2`, `ApfelGrotezk-Regular.woff2`, `PaperMono-Regular.woff2`. Until then, the page uses system fallback fonts.
