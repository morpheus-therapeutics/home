# Morpheus Therapeutics website

A static site: `index.html` (home) and `leadership.html`, plus images in `assets/`. No build step.

## Structure

```
index.html            the home page (HTML, inline styles, a few lines of JS for the mobile menu)
leadership.html       Management and Scientific Advisory Board (shares the header and footer markup with index.html)
terms.html            Terms of use (same header and footer)
privacy.html          Privacy policy (same header and footer)
sitemap.xml, robots.txt  for search engines; add new pages to sitemap.xml
assets/favicon.svg    browser tab icon
assets/img/           photos, team portraits and partner logos
.nojekyll             tells GitHub Pages to serve files as-is
```

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Hosting

Served by GitHub Pages from the `main` branch (root folder). Pushing to `main` republishes the site.

## Custom domain

1. Settings → Pages → Custom domain: enter the domain.
2. At the registrar:
   - Apex domain: `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - `www`: `CNAME` to `morpheus-therapeutics.github.io`.
3. Once the certificate is issued, tick "Enforce HTTPS".

## Contact form

The form posts to Formspree.
