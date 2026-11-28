# HailaFlo Storefront

HailaFlo’s storefront for reusable period underwear, overnight boxer shorts, bundles, and the First-Period Teen Starter Kit. Customers can browse the range, compare sizes and fabrics, and follow marketplace links to buy. The site also includes a care guide, FAQs, and a contact form.

## Run locally

You’ll need Node.js with npm and Python 3. From the repository root, install the locked dependencies, build the Tailwind stylesheet, and start a local HTTP server.

```sh
npm ci
npm run build
python3 -m http.server 8000
```

Open [the local storefront](http://localhost:8000/). Run `npm run dev` in a second terminal to rebuild the stylesheet as you edit. Keep the HTTP server running to preview the changes.

## Project files

| File | What it does |
| --- | --- |
| [index.html](index.html) | Homepage and marketplace links |
| [shop.html](shop.html) | Product grid, search, and sorting |
| [single-product-page.html](single-product-page.html) | Shared product page for galleries, variations, and care information |
| [assets/js/script.js](assets/js/script.js) | Product catalog, pricing, and storefront interactions |
| [assets/css/tailwind.css](assets/css/tailwind.css) | Tailwind entry point and theme tokens |
| [assets/css/custom.css](assets/css/custom.css) | Shared component styles and responsive rules |
| [netlify.toml](netlify.toml) | Netlify build settings and redirects |

Product pages use a catalog slug, such as `single-product-page.html?product=full-cycle-system`. Edit the catalog in `assets/js/script.js` to update product copy, pricing, and gallery images.

## Deployment

Netlify runs `npm run build` and publishes the repository root. It redirects the legacy cart, checkout, and registration URLs to the shop and handles submissions from the contact form. Use a Netlify deploy preview to test form submissions.

## Credits

The storefront was adapted from the [Tailstore v4 template](https://github.com/spacemadev/tailstore4). The upstream template credits [Freepik](https://www.freepik.com/) for some original template imagery.
