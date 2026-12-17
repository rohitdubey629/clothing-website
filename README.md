# Saroj Awadh — Men's & Kids Fashion — website

A single-page static website: one `index.html` with its pictures in `images/`.
No build step, no server. Forms open WhatsApp with the visitor's details filled in.

## Change the details

- **WhatsApp number:** at the bottom of `index.html`, `const WHATSAPP = '91…'` (country code + number, digits only).
- **Phone, address, text:** edit them directly in `index.html`.
- **Pictures:** `images/store-*.jpg` are photos of the shop; `images/cat-*.jpg` are close-ups cut from them, used for categories and products. To use other photos, put them in `images/` and change the `src` of the `<img>` tags.
- **Prices:** products show "Fair price · ask on WhatsApp". Put real prices in the `<p class="price">` lines if you want them shown.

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

## Cinematic design

A second, dark design lives in `cinematic/index.html`. It uses the same photos from
`images/`, the same products and the same WhatsApp messages. Once the site is published
it opens at `https://<your-username>.github.io/clothing-website/cinematic/`.

- Change the phone numbers, WhatsApp number and map link in the block at the top of
  the `<script>` near the end of the file (`PHONE`, `PHONE_2`, `WHATSAPP`, `MAP_LINK`).
- The hero cycles through three photos (`hero-inside.jpg`, `hero-rack.jpg`,
  `store-front.jpg`). To use other photos, change the three `<img>` lines inside
  `<div class="scene">`.
- To make the cinematic design the main page, swap the two files: move the old
  `index.html` into a folder and copy `cinematic/index.html` to the root, then change
  every `../images/` to `images/` in it.
