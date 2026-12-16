# Saanjh clothing store — website

A single-page static website: one `index.html` with its pictures in `images/`.
No build step, no server. Forms open WhatsApp with the visitor's details filled in.

## Change the details

- **WhatsApp number:** at the bottom of `index.html`, `const WHATSAPP = '91…'` (country code + number, digits only).
- **Phone, address, text:** edit them directly in `index.html`.
- **Pictures:** put real photos in `images/` and change the `src` of the `<img>` tags.

## See it on your computer

Open `index.html` in a browser, or run `npx serve .` in this folder.

## Publish on GitHub Pages

1. Create an empty repository on GitHub (for example `clothing-website`).
2. Push this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/clothing-website.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/clothing-website/`.

All links and pictures use relative paths, so the site also works on a custom domain
(Settings → Pages → Custom domain).
