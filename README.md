# contentda. — Creative Content Studio Portfolio

A responsive, single-page portfolio website for **contentda.**, a creative content studio founded by Payal Kumari.

## Files

- `index.html` — page structure, content, SEO metadata and favicon reference
- `style.css` — responsive editorial styling and CSS-made artwork
- `script.js` — mobile navigation, current year and subtle scroll reveals
- `favicon.svg` — simple text-free monogram favicon

## Run locally

No build tools or installation are required.

1. Download and unzip the project.
2. Open the `contentda-portfolio` folder.
3. Double-click `index.html` to open it in your browser.

For a local development server, open the folder in VS Code and use the Live Server extension, or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Edit the contact email

The contact email is currently `pylclgemail@gmail.com`. To change it, update the `mailto:` link and visible email text in `index.html`.

## Publishing with GitHub Pages (free)

1. Create or sign in to a GitHub account.
2. Create a new public repository named `contentda-portfolio`.
3. Upload `index.html`, `style.css`, `script.js`, `README.md` and `favicon.svg` to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to provide the published URL.

## Connect payalkumari.cv

Before changing DNS, sign in to the registrar where you purchased `payalkumari.cv` and confirm that the domain is active, not pending verification, and that you can manage DNS records.

In the GitHub repository's **Settings → Pages → Custom domain**, enter `payalkumari.cv` and save. GitHub may ask you to verify domain ownership. Follow its displayed instructions.

At your domain registrar, add the DNS records currently specified in GitHub Pages documentation/settings. The typical GitHub Pages setup uses:
- An apex/root domain (`@`) with GitHub Pages A records.
- `www` as a CNAME pointing to your GitHub Pages host name.

Use the exact current values shown by GitHub's official Pages documentation; do not copy DNS values from an unrelated host. Remove conflicting old records only after checking what they point to.

Once DNS has propagated, return to **Settings → Pages** and enable **Enforce HTTPS** when the option becomes available.

## Before sharing

- Test the navigation on a phone and laptop.
- Test the email link.
- Check that the custom domain loads with HTTPS.
- Replace or update any content that no longer reflects your services.
- Morrow Coffee is clearly labelled as a fictional concept project. It is not a real client engagement, and no campaign results or testimonials are claimed.

## Notes

- This is a static HTML/CSS/JavaScript website. It does not require a database, API key or paid hosting.
- Google Fonts are loaded from Google Fonts. If unavailable, the site falls back to system serif and sans-serif fonts.
- No generated or stock images are used. Decorative visuals are made with CSS.
