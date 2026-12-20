# Omicron Industrial Solutions Website

A responsive React + Vite company/product catalogue website built from the supplied 8-page Omicron catalogue.

## Requirements
- Node.js LTS (https://nodejs.org/)
- VS Code (recommended)

## Run locally
1. Extract the ZIP folder.
2. Open the `omicron-website` folder in VS Code.
3. Open Terminal > New Terminal.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL shown by Vite (usually http://localhost:5173).

## Create production build

```bash
npm run build
npm run preview
```

The production website files will be generated in the `dist` folder.

## Edit content
- Product names, descriptions, categories and specifications: `src/main.jsx` in the `products` array.
- Customer names: `customers` array in `src/main.jsx`.
- Website colours and layout: `src/style.css`.
- Catalogue PDF: `public/catalogue.pdf`.
- Catalogue page images: `public/images/`.

## Important before publishing
- The enquiry form currently opens WhatsApp with the entered details; it does not store enquiries in a database.
- Confirm the WhatsApp number, email, GSTIN, branch address and customer-logo permissions before going live.
- The contact details and product information were transcribed from the supplied catalogue. Verify any catalogue text that may be unclear in the source artwork.
