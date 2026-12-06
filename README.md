# Reinvented Works

A static marketing website for the Reinvented Works dual smart switch cover plate. The site highlights the product’s flush-fit design, screwless installation, material benefits, compatibility, and purchase CTA in a polished storefront layout.

## Project Overview

This project is a lightweight front-end landing page built with:

- HTML
- CSS
- JavaScript
- No build step or framework required

The page includes:

- hero with the main buy button
- "Why it fits" side-view comparison and key specs
- compatibility list
- 3-step install guide
- photo gallery and FAQ
- light/dark theme (remembered per visitor) and mobile menu

## Project Structure

- `index.html` — main page structure and content
- `style.css` — layout, theme, responsive styling, and UI components
- `script.js` — theme switch, navigation behavior, and simple interactions
- `images/` — original full-size product and brand assets
- `images/web/` — compressed versions the page actually loads (WebP photos, logos, social preview image)
- `favicon.png`, `apple-touch-icon.png` — browser and home-screen icons

## Updating the Amazon link

Every "Buy on Amazon" button uses the same URL. Search `index.html` for `amazon.com` and replace each one (there are 4) with the product listing URL.

## After changing style.css or script.js

`index.html` loads them as `/style.css?v=...` and `/script.js?v=...`. Change the date after `v=` whenever you edit either file, so browsers download the new version instead of a cached copy.

## Local Development

Preview the site with a simple local server:

```bash
python -m http.server 8000
```

Run it from the project folder. Asset paths start with `/`, so open the site through the server rather than double-clicking `index.html`.

Then open:

```text
http://localhost:8000
```

## Notes

- The design uses custom fonts loaded from Fontshare.
- The site is fully static and can be hosted on GitHub Pages, Netlify, Vercel, or any basic static hosting provider.
- Assets are stored in the `images/` folder and referenced directly from the HTML.

## Deployment

This site can be deployed as a static site with no special build tooling. Typical options:

- GitHub Pages
- Netlify
- Vercel
- Azure Static Web Apps

## License

This project does not currently include a license file. If you plan to publish or distribute it publicly, consider adding one.
