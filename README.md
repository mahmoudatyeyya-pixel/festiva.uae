# Festiva

Static website for Festiva, a festival &amp; event production company in the UAE. Plain HTML/CSS/JS — no build step required.

## Preview locally

From the project root, start any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. Stop the server with `Ctrl+C`.

Alternatively, use the VS Code "Live Server" extension, or:

```bash
npx serve .
```

## Project structure

```
index.html      Home
about.html      About
events.html     Events / portfolio
services.html   Services
gallery.html    Gallery
contact.html    Contact
css/style.css   Shared styles
js/main.js      Nav toggle, gallery filters, contact form placeholder
```

## Deploying with your domain (festiva-uae.com)

This repo includes a `CNAME` file for GitHub Pages, already set to `festiva-uae.com`.

1. In the GitHub repo, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to `Deploy from a branch`, pick the branch this site lives on, and folder `/ (root)`.
3. Save. GitHub Pages will publish the site at `https://<username>.github.io/<repo>/` and pick up the custom domain from `CNAME`.
4. At your domain registrar, point DNS for `festiva-uae.com`:
   - `A` records for the apex domain to GitHub Pages' IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - or a `CNAME` record for `www` to `<username>.github.io`
5. Back in **Settings → Pages**, check **Enforce HTTPS** once DNS has propagated.

## Editing content

All content is plain HTML — open any `.html` file and edit the text directly. Shared styles live in `css/style.css`; the nav/footer markup is repeated at the top and bottom of each page (no templating layer), so if you add/rename a page, update the `<nav>` and `<footer>` blocks across all pages.

Images are currently placeholder gradient blocks (`.media-block`). Replace them with real `<img>` tags once photos are available.
