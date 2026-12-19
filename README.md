# SHRRI SAINATH AGENCY – Quotation app (PDF export & sharing)

Vanilla-JS + Vite app. Price list: 1,126 products (15.09.2026). `model` is the primary key; duplicate models carry their variant, e.g. `JTS007KS (JRT4/12)`.

## Run
```bash
npm install
npm run dev          # demo mode (no .env): local storage, no login
```

## Connect Supabase (production)
1. Create a project → SQL Editor → run `supabase/schema.sql`.
2. Table Editor → `products` → Import data from CSV → `supabase/products.csv`.
3. Authentication → Users → add your staff (email + password). Disable public sign-ups.
4. `cp .env.example .env`, fill URL + anon key, then `npm run build` and upload `dist/` to Netlify / Vercel / Cloudflare Pages / any HTTPS host.
   (Native file sharing on phones requires HTTPS.)

## Letterhead
Edit `src/config.js` – shop address, phone, email, GSTIN, tagline, terms, optional logo (`/public/logo.png`).
Layout/colours of the PDF are in the CSS block at the top of `src/pdf.js`.

## How section 4 is implemented
| # | Requirement | Where |
|---|---|---|
| 1–2 | Letterhead PDF with all fields | `src/pdf.js` |
| 3 | English + Marathi, fonts embedded | Noto Sans / Noto Sans Devanagari bundled with the app (no CDN); browser does the Devanagari shaping |
| 4 | One-click download | "Download PDF" in the quotation dialog |
| 5–7 | Share: Web Share API (PDF file) → fallback download + WhatsApp link + email | `quoteModal()` in `src/main.js` |
| 8 | Desktop: download + copy secure link | same dialog |
| 9–10 | PDFs in Supabase Storage, linked via `quotations.pdf_path`; History → Open → download/share | `src/store.js`, `schema.sql` |
| 11 | PDFs built only from the saved `snapshot` JSON | `getBlob()` regenerates from `rec.snapshot` |
| 12 | `SSA-Quotation-2026-001.pdf` | `pdfFilename()` |

Quotation numbers (`SSA-YYYY-NNN`) are allocated atomically in Postgres (`create_quotation()`).
Share links are `…/#/q/<uuid>`; the file sits at `<random-uuid>/<filename>.pdf` in a public-read bucket with listing disabled.

## Known trade-offs
* PDF pages are rendered from HTML at ~170 dpi and embedded as images, which guarantees correct Marathi conjuncts, but text in the PDF is **not selectable/searchable**.
* `ST150D (ESMS7W-08)` has a source price of ₹100 (parsing error) – imported as inactive (`is_active=false`) so it never appears in quotes. Correct the price and set it active when known.
