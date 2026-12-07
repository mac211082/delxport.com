# delxport.com — version log

Each release is a full zip named `delxport-site-vN.zip`. The live version is shown
in the first lines of every page's source: `<!-- delxport-site vN · date -->`.

## v9 — 7 Dec 2026
- Keyword update from the Google Ads Keyword Planner export (7 Dec 2026, India, INR) on 16 English blog posts.
- Search-led <title>, meta and og descriptions on 12 posts (e.g. "importer exporter code / IEC number / APEDA
  registration", "basmati rice export from India", "export documents", "spices export from India",
  "rice export from India to UAE", "export company Delhi", "export payment terms", "air export").
- New "Quick answers" section (2–4 Q&As) at the end of all 16 posts, with matching FAQPage structured data.
- BlogPosting keywords extended, dateModified 2026-12-07, "updated 7 Dec 2026" shown under the date;
  sitemap lastmod updated for these posts. H1s, URLs and translations unchanged.

## v8 — 4 Dec 2026
- Live price desk (desk.html): new products "Fresh Vegetables & Fruit (air)" and "Fresh Flowers (air)"
  with their own varieties (okra, bitter gourd, drumstick, curry leaves, pomegranate, figs; marigold,
  rose, tuberose, garlands). Choosing one switches the form to air freight: shipment size in kg,
  destination airports, FCA/CPT/CIP terms, export cartons, weekly/festival orders.
- Air quotes show and print (quotation/proforma PDF) a price per kg, with Delhi IGI as the loading airport.
- Admin console: air orders are priced in $/kg and listed in kg; container orders unchanged.
- Fresh-by-air page (all 7 languages): "Get a live air-freight quote" button opens the desk on fresh produce.
- No database rule changes needed: air weight is stored in the existing tonnage field (500 kg = 0.5).

## v7 — 3 Dec 2026
- All 30 older blog posts translated into Arabic, French, Russian, Spanish, German and Malay
  (180 new pages): every language blog now has the full 36 posts, Jan 2023 – Dec 2026,
  each carrying its English original's date.
- Topic filter chips on each language's blog index; related posts now show the same topic first.
- "Read in" switcher on every English post now lists all 7 languages.

## v6 — 3 Dec 2026
- Whole public site translated into Arabic, French, Russian, Spanish, German and Malay: home,
  7 product pages and the Company page (quote form included) in each language folder,
  e.g. delxport.com/fr/ and delxport.com/ar/delxport-rice.html. Shipment-tracking demo translated too.
- Language selector (globe + code, e.g. "FR") in the header of every page, English included; it
  opens the same page in the chosen language, or that language's blog index for posts not yet translated.
- Translated blog pages now link to translated product pages, and their footers are translated.
- hreflang alternates on all site pages; translated site pages added to the sitemap.
- The six v4 posts re-dated across Sep–Dec 2026 (15 Sep, 6 Oct, 27 Oct, 10 Nov, 24 Nov, 1 Dec),
  and every translation carries the same date as its English original.
- Still English-only: price desk, admin console, and the 30 older blog posts (to follow in batches).

## v5 — 3 Dec 2026
- Multilingual blog: 6 languages in their own folders — /ar/ (Arabic, right-to-left), /fr/ (French),
  /ru/ (Russian), /es/ (Spanish), /de/ (German), /ms/ (Malay).
- Translation batch 1: the 6 newest posts (from v4) in all 6 languages = 36 translated pages.
- A blog index per language (e.g. /fr/blog.html), with a language bar on the English blog index.
- "Read in" language switcher on every translated post and its English original.
- hreflang alternates, canonical and Open Graph tags on all translated pages; translated URLs in sitemap.
- Menus, buttons, dates and WhatsApp messages localised; footer company details stay in English.
- Still English-only: the 30 older posts (batches 2–6 to follow) and the product pages.

## v4 — 3 Dec 2026
- 6 new buyer-intent blog posts (36 posts in total):
  - 1121 basmati rice export price per ton: what's inside an FOB quote
  - How to verify an Indian food exporter before you pay
  - Importing basmati rice from India to the UAE
  - How to import spices from India: a first-order checklist
  - Supplying Maldives resorts from India
  - Indian grocery wholesale by mixed container
- New "Groceries" topic filter on the blog index.
- Home page "From the blog" strip now shows the newest posts.
- New posts carry canonical, Open Graph and keyword tags; sitemap updated with lastmod.
- Version marker added to every page.

## v3 — 26 Oct 2026
- Blog launched: 30 buyer-guide posts, blog index with topic filter, related posts.
- sitemap.xml and robots.txt (price desk and admin kept out of search).
- Google Analytics 4 tag (G-XWC76FS2JT) on all pages except admin.

## v2 — Oct 2026
- Full site rebuild: Company page with registered office, IEC and quote form.
- New Fresh by air and Private label pages; product range expanded.
- Unconfirmed certification badges removed (only IEC and APEDA shown).
- Figs corrected to Pune/Mumbai origin.

## v1 — Jul–Aug 2026
- Six-page static site (home + rice, pulses, spices, groceries, hotel containers) with product photos.
- Firebase price desk (desk.html) and admin console (admin.html), sample step of the deal pipeline.
- WhatsApp buttons wired to +91 87009 20040 with per-page messages (Aug 2026).
