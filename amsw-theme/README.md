# AMSW — Shopify Theme

**Anger Management Sportswear** — Premium oversized streetwear brand est. 2007.

## File structure

```
amsw-theme/
├── assets/
│   ├── amsw.css          ← All styles
│   └── amsw.js           ← JS (scroll reveal, cart count, size selector)
├── config/
│   ├── settings_schema.json
│   └── settings_data.json
├── layout/
│   └── theme.liquid      ← Main layout
├── locales/
│   └── en.default.json
├── sections/
│   ├── announcement-bar.liquid
│   ├── header.liquid
│   ├── hero.liquid
│   ├── featured-collection.liquid
│   ├── manifesto.liquid
│   ├── features-bar.liquid
│   ├── email-signup.liquid
│   └── footer.liquid
└── templates/
    ├── index.json        ← Homepage
    └── product.liquid    ← Product page
```

## Deploy til Shopify via GitHub

1. Gå til Shopify Admin → Online Store → Themes
2. Klik **Add theme** → **Connect from GitHub**
3. Vælg dit repository: `AMSW`
4. Vælg branch: `main`
5. Klik **Connect**
6. Tryk **Publish** for at gøre temaet aktivt

## Næste skridt

- Tilføj produktbilleder i Shopify Admin
- Opret navigation under Online Store → Navigation → Main menu
- Sæt Instagram/TikTok URLs i Footer-sektionen
- Upload hero baggrundsbillede i Hero-sektionen
