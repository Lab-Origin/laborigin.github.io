# Lab Origin website

Static website for **Lab Origin**, intended for the GitHub Pages repository
`laborigin/laborigin.github.io`.

The site uses only HTML, CSS, and a tiny amount of vanilla JavaScript. It has no
build step, runtime dependencies, cookies, external fonts, or third-party assets.

## Structure

```text
/
├── index.html
├── styles.css
├── assets/
│   └── lab-origin-mark.svg
├── products/
│   └── luna.html
├── privacy/
│   └── luna.html
├── terms/
│   └── luna.html
├── support/
│   └── luna.html
└── README.md
```

## Preview locally

The pages can be opened directly, but a local HTTP server gives the most accurate
preview:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create the public repository `laborigin/laborigin.github.io`.
2. Copy these files to the repository root.
3. Commit and push to the default branch:

   ```bash
   git add .
   git commit -m "Launch Lab Origin website"
   git push origin main
   ```

4. In the repository on GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.

GitHub will publish the site at `https://laborigin.github.io/`. Because this is a
user/organization Pages repository, all relative links work from the domain root
without additional configuration.

## Updating Luna

- Replace the three screenshot placeholders in `products/luna.html` when product
  images are ready. Put optimized WebP or AVIF files in `assets/`.
- Replace the disabled Google Play placeholder with the production store URL.
- Confirm that `support@laborigin.com`, `privacy@laborigin.com`, and
  `legal@laborigin.com` are active before launch.
- Have the Privacy Policy and Terms reviewed for the jurisdictions in which Luna
  will be distributed. The current text reflects the described product
  architecture but is not a substitute for legal advice.
- Update the effective dates whenever the legal pages change materially.

## Adding another product

Create matching pages under `products/`, `privacy/`, `terms/`, and `support/`,
reuse the shared classes in `styles.css`, and add the product to the home-page
Products section. Keeping product-specific pages in parallel folders makes
future expansion predictable without adding a build system.

## Performance notes

- No external requests are required to render the site.
- The brand mark is a small inline SVG file.
- System fonts avoid font downloads and layout shifts.
- CSS is shared across all pages and can be cached by the browser.
