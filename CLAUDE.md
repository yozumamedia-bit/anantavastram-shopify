# Ananta Vastram — Shopify theme

Custom Shopify Online Store 2.0 theme for Ananta Vastram, a luxury handwoven Tamil menswear label (veshtis, kurtas, wedding sets). Built on **Dawn v9.0.0** (this repo is a stripped Dawn; no Dawn git history). Owner: Tharun Palla, Yozuma Media & Analytics. Client approvers: Kamalam Moorthy (chief designer, weaver), Jishnu.

**Design source of truth:** the design canvas at
https://claude.ai/code/artifact/00300329-5e1f-4940-9963-67387370613a
(artboards: Opening, Homepage, About, Collections, Exclusive, Gallery, Stories, Type pairings). Reproduce it; do not invent new sections without asking.

## Stack decisions (settled — don't relitigate)
- Liquid theme on Dawn. No headless, no Hydrogen, no Tailwind, no Bootstrap, no jQuery.
- Plain CSS with custom properties. `assets/av-base.css` (tokens, type roles, header, footer, opening) and `assets/av-sections.css` (one block per section). Both already written — extend, don't restyle.
- Fonts (decided 22 Sep 2026): **General Sans** (Indian Type Foundry, Fontshare licence — free for commercial use) self-hosted as `assets/general-sans-300.woff2` / `-500` / `-700`, exposed as `--av-font-sans`. Light 300 = body, labels, credo and page openers; Bold 700 = sub-headings and product names; Medium 500 = prices, counts, numerals. **Karla** (body font picker, `karla_n3`) is kept only for header nav, footer links/titles and showcase captions via `--av-font-nav`. Marcellus and Rubik Mono One are retired (the heading font picker is unused). Wordmark text fallback = Cormorant 700 (`cormorant_n7`, Shopify library — Cormorant Garamond is not available). No Google Fonts runtime call. Production wordmark is **Montage Serif** (licence to be confirmed) — support an SVG logo upload in header/opening settings.
- Minimal JS, Dawn's Web Component style. Files: `av-opening.js` (once-per-session sequence via `sessionStorage`), `av-reveal.js` (IntersectionObserver adds `.is-in` to `.av-reveal`), `av-video.js` (tap-for-sound on loops).
- Shopify CLI 3 for dev (`shopify theme dev --store <dev store>`); Theme Check as linter; GitHub integration: `main` → live theme, `develop` → unpublished theme. No Shopify store exists yet (Sep 2026) — build blind, verify when the Partner dev store is created.

## Palette (proposed — ratify with client)
kumkum `#9E1B1E` · kumkum-deep `#7A1216` · ivory `#F5EFE3` · ink `#4A4541` · greys `#6B6560` `#A8A29B` `#D9D2C5` · dark `#1E1A17`.
Rule: red header/footer/bands, ivory page, red text. Kara colours appear only in product photography, never in UI chrome.

## Type roles (classes in av-base.css)
`.av-statement` General Sans Light (credo 40px, page openings, About headline; sentence case) · `.av-sub` General Sans Bold (sub-headings 40px, collection names, chapter titles; sentence case, never uppercase) · `.av-name` General Sans Bold 26px · `.av-price` General Sans Medium 18px · `.av-body` General Sans Light 16px · `.av-label` General Sans Light 12px, 0.16em tracked uppercase, grey-1 · `.av-numeral` General Sans Medium Roman numerals · header nav / footer links Karla 400 12px tracked uppercase (`--av-font-nav`).

## Header (every page)
Red pane, sticky. Left = brand only: **Stories · Gallery · About**. Centre = wordmark (white). Right = commerce only: **Collections · Products · Commissions** + search, account, bag icons (inline SVG, stroke 1.5). Mobile: burger → full-screen red drawer with the two groups. No Tamil script in the header.
Footer: red; brand + newsletter; columns **The house** (Stories, Gallery, About) · **Shop** (Collections, Products, Commissions) · **Orders** · **Contact**; legal line + INR selector.

## Opening sequence (once per session)
Fixed red overlay, wordmark fades in (1s), holds 0.4s, overlay slides up (`translateY(-100%)`, 900ms) and the sticky header appears beneath. `sessionStorage.avOpened = 1` prevents replay. Respect `prefers-reduced-motion`. No loader graphic (an infinity line was tried and rejected).

## Page structures
**Homepage (`templates/index.json`)**, in order:
1. `av-hero` — one full-viewport still, no text, no button.
2. `av-credo` — label + Light statement + hairline.
3. `av-showcase-three` — three tall images, Roman-numeral captions only.
4. `av-story` — image left, text right, one text link.
5. `av-film-banner` — full-bleed: 2/3 silent loop (tap opens the collection film with sound) + 1/3 tall still; caption line below.
6. `av-drop-banner` + `av-product-rows` — collection name band, then products **one per row, three columns**: image (520px) | numeral+tier, name, description, "How it is made" | price, edition, availability, shipping, "View the piece". Never a grid. Homepage shows the two latest open collections, three pieces each.
7. `av-commissions-row` — **Commissions** band (advert; "On enquiry", a line routing wedding buyers to the in-stock Occasional pieces, link to the Commissions page).
8. Footer.

**Collections (`templates/list-collections.json`)** — index of named collections (Mullai, Kovil …; never numbered), latest `opens_on` first. Each collection not closed: large band — ensemble image | "Collection · season", stage chip (Opens [date] / Open / All placed), name, theme line, paragraph, counts (pieces / remaining), six tiles once open. Closed collections: compact, under "Closed collections". No commission content here.

**Product (`templates/product.json`)** — to design; follow the row anatomy + Dawn accordions (Description · How it is made · Shipping · Care) + weaver name, collection name, edition count, kara colour name. WhatsApp block. Notify-me for sold-out pieces. Commission pieces: "On enquiry", no price, no order button, an enquiry link.

**Commissions (`templates/page.commissions.json`)** — the only made-to-order line (was "Exclusive"; not a collection). Statement "One piece, for one person, made once."; full-bleed exemplar (gold groom set) with wearer/weaver credit; four steps (conversation → cloth and motif → the loom → fitting and delivery); two "what can be made" cards; red terms band (capacity, deposit, lead time, price never discounted); enquiry form (name, email/phone, occasion, date, city, notes) + WhatsApp link.

**About (`templates/page.about.json`)** — editorial chapters: statement "Cloth without end." + name meaning; full-bleed unit photo with place/credit; collection film block; I The loom decides first; two archive loops; II Kamalam Moorthy (portrait, italic pull-quote, interview video — portrait pending her sign-off); III Every piece carries a name (4 weaver portraits); IV How the house works (red band, 01–04: limited number, commissions made to order, worn by real people, one price); closing two images + routes (Stories / Gallery / Commissions).

**Gallery (`templates/page.gallery.json`)** — starts directly with images (no intro). Last three campaigns, each: image grid (lead 8/4 + stacked, row of three, 4/8 + loop) then title/season/credits (photographs, wearers named with consent, location, pieces). Link to campaign archive. No prices.

**Collection pages (`templates/collection.json`)** — each named collection is one page, `/collections/<handle>`, with three tabs, **01 Story · 02 Looks · 03 Pieces** (Zara Studio's editorial · lookbook · collection pattern, rebuilt around named wearers, weavers and motifs). The page finds its `collection_meta` entry through the entry's `collection` field. Header + tabs: `snippets/av-coll-head.liquid` (rendered by `sections/av-coll-header.liquid`); panels switch in place (`assets/av-coll.js`, `data-av-panel`, `#looks`, `#pieces`). Story: opening image → design note → motif plates → the hands → film → credits → onward band (or notify band before opening). Looks: editorial grid; each look opens a native `<dialog>` panel from the right listing its pieces, plus a "By commission" row. Pieces: `av-product-rows`. Stage (`status`) locks tabs: teaser = Story only; reveal = Story + Looks. The same template serves `/collections/all` (the Products page) — sections key on the handle. No numbered collections, no "series" (retired 26 Oct 2026).

**Stories (`templates/blog.json`, `article.json`)** — journal. Featured article full-width image + Light statement headline; tabs All · Weavers · Embroidery · Motifs and design · The house (article tags); posts as alternating 5/7 rows (image | section·date·read time, Bold title, dek, Read); a video post uses an article video metafield; "Earlier" 3-up grid; monthly letter sign-up line. Article page: 2/8/2 grid, 18px body.

## Data model (create in Shopify admin; document in docs/setup.md)
**docs/setup.md is the source of truth for every field.** Namespace **`custom`** (Shopify rejects namespaces under 3 characters, so `av` never existed). Metaobjects: `collection_meta` (one per named collection — name, theme, season, status[teaser|reveal|open|closed], opens_on, closes_on, story, design_note, ensemble_image, film, collection ref (required), motifs, weavers, looks, credits; web pages off) · `look` · `motif` · `weaver` (name, unit_or_village, district, in_their_words, portrait, consent_date, role, years) · `campaign`.
Product metafields: `custom.collection` (→ collection_meta), numeral, tier (everyday | occasional | commission), weaver, edition_total, loom_hours, motif_name_ta/en, yarn, dye, lead_time_weeks (commissions), kara_colour, cloth_*, worn_with, how_made, care, hsn.
**Availability (decided 26 Oct 2026):** Everyday and Occasional pieces are held in stock in limited number — remaining = Shopify inventory (track on, continue selling off), sold out at 0 and kept listed. Only Commissions are made to order: "On enquiry", no price, no order button. One rule, `snippets/av-edition-line.liquid`. `custom.edition_placed` and collection `custom.series` are unused.
Article metafields: `custom.read_time`, `custom.video`. Blog tags = sections.

## Content rules
No lorem ipsum. Facts not yet known stay as bracketed placeholders `[weaver name]`. No discount UI anywhere, ever. No "Sale", no urgency copy. Real wearers only, named. Copy voice: plain, specific, no explicit luxury/eco claims.

## Build order
1. `layout/theme.liquid`: link av-base.css + av-sections.css, font settings, opening overlay, reveal script.
2. `sections/av-header.liquid`, `av-footer.liquid`; point `header-group.json` / `footer-group.json` at them.
3. Homepage sections + `index.json`.
4. Collection templates + tiles.
5. Product template.
6. Commissions page sections + template.
7. Blog/article templates.
8. About, Gallery.
9. `docs/setup.md`, `.github/workflows/theme-check.yml`, README.
Run `shopify theme check` before every commit.

## Copy and structure as of 13 Nov 2026 (website copy Draft 4, overrides anything above that disagrees)
- Ananta Vastram designs and embroiders; it does not weave. Cloth comes from handloom weavers across India (no towns named). No weaver names on pieces, no "worn by real people". Kamalam Moorthy (Founder · Chief designer) draws every design; Sekhar, senior artisan, embroiders every piece. Voice is always "we". No em dashes, no semicolons. "Zari", never "real" or "tested".
- Tagline "Handcrafted in Tamil Nadu." stays (homepage label, footer, home title). No season label: collections read "Collection" only.
- Homepage: hero, credo, showcase, story, then **collection bands** (`av-drop-index` with `home` + `show_strip`): photograph, name, theme line, piece names, one link "See the collection". Product rows are no longer on the homepage. Then the Commissions band (paragraph + "Begin a commission" + "Book a studio visit" on WhatsApp).
- Products page (`/collections/all`) is a **grid**, four across (two on phones): photograph, collection, name, price. Inside a collection the Pieces tab keeps one piece per row.
- Stock counts are never printed ("In stock" / "Sold out"). Dispatch in six to eight days. Sold-out pieces are made again on demand ("Tell me when it is back").
- Product page: Availability, You receive, description with a Details list in the product description (Fabric, Embroidery, Colour, Border, Length, Design, Embroidery by), panels How it is made · Colour and cloth · Shipping · Returns · Care, then "Before you order" (five questions).
- Commissions: eight to ten weeks from the day the conversation is finalised (includes drawing the design); 30% deposit once the design is approved; cannot be returned. No hand delivery anywhere.
- Returns: collection pieces within 7 days if unworn; faults reported within 48 hours. Full text in Settings → Policies (refund policy has `#handloom` and `#care` anchors).
- Phone +91 99623 00009 (`av_phone_number`), WhatsApp +91 98400 02288 (`av_whatsapp_number`).
- Layout grid (13 Nov 2026, end of `av-sections.css`): every heading-left, text-right section uses two equal columns with `--av-col-gap`, so right columns start on the centre line. Two columns hold down to 700px (iPad portrait gets the page layout); below 700px everything stacks. Tablets (700 to 1100px) use a 32px gutter. Add new sections to that block rather than giving them their own column ratios.

## Corrections of 14 Nov 2026 (Kamalam's note, overrides Draft 4 where they disagree)
- Pieces renamed: "Puri Jagannath Temple" is now **The Architecture of Odisha** (`/products/the-architecture-of-odisha`); the temple's name is not used anywhere on the site. "The Chariot That Carried a Culture" is now **Ratham** (`/products/ratham`). Old addresses redirect.
- Returns: collection pieces are returned **only if they arrive damaged** (write within 48 hours with photographs). Every order is confirmed by chat or email before dispatch. The 7-day return is gone.
- We ship to the USA from Chennai. Stock is held in Chennai only.
- New copy says "our senior artisan, with 35 years of experience". Voice stays "we".
- About: "From the loom to the frame" removed (chapters are I Kamalam Moorthy, II The weavers, III How the house works, which lists Small numbers, Commissions, Occasional, Everyday, One price).
- Gallery: `av-campaign` has a `whole` setting (on): photographs at their own proportions in columns, never cropped.
- Collection page: the opening photograph stands beside the story (`av-coll-story`). Product page: one photograph at a time with arrows, a counter and "+" for every photograph.
- Type weights (15 Nov 2026): Bold 700 is used only on the large headings (`.av-sub--l`: collection names, the homepage story heading, Story-tab section heads). Every other sub-heading, product name and story heading is Medium 500.
- 16 Nov 2026: homepage hero is a pair on tablets and larger (`av-hero` with `whole` + `image_2`): the man at the wooden door beside the temple being embroidered; phones show the door photograph alone. Product page carries "See it before you pay" under the Order button (returns stay damage-only). Phone number is shown at the top of Contact and Commissions (`av-page-intro` `show_phone`), beside both forms and in the phone menu (`snippets/av-phone-link.liquid`). The WhatsApp button steps aside while a phone or tablet page is scrolled down. Shopify has only an India shipping zone: USA orders are taken by WhatsApp or email, and the shipping text says so.
- Prices (16 Nov 2026): stored and charged in rupees, shown in Indian grouping. `snippets/av-money.liquid` wraps each price so `assets/av-currency.js` can show an approximate US dollar price: automatically for visitors Shopify detects in the USA, or by the INR / USD switch in the footer. Rate = theme setting `av_usd_rate` (rupees to one dollar; 0 switches it off). The bag always shows rupees. Shopify itself is INR-only with an India-only market.
- Product page has a Size guide panel (veshti is one length; kurta table from the house's size guide, inches).
- Spacing (16 Nov 2026): one moderate section space, `--av-section` = 72px desktop, 56px tablets, 48px phones. Do not add fixed 96px or 120px section paddings. The shipping line is a single red row with dots and no rules (`snippets/av-ship-strip.liquid`).
- Homepage hero (16 Nov 2026, replaces the pair): a row of four upright photographs, two by two on phones (`av-hero` with `image`, `image_2`, `image_3`, `image_4`; class `av-hero--four`).
- Homepage (16 Nov 2026, afternoon): the open collections stand side by side as two columns (`.av-drop-pair` in `av-drop-index`, on the homepage and on the Collections page alike, two per row), each a smaller photograph with its words beside it. "The house" (`av-story`) keeps its centred photograph-and-words layout (a full-bleed version was tried and undone).
- Photograph sizes (16 Nov 2026): every upright photograph box is 2 / 3 and every wide one 3 / 2, enforced in `snippets/av-media.liquid` (full-width banners wider than 1.7 to 1 keep their band proportion; `free: true` opts out). Do not introduce other proportions. Page-opening paragraphs (`.av-intro`) start level with the heading's first line and are justified.

## Changes of 21 Nov 2026 (override anything above that disagrees)
- Shipping: "We ship worldwide from Chennai." everywhere (no "USA" wording). Shopify still has only an India shipping zone, so orders to any other country are taken on WhatsApp or by email, and the shipping text says so.
- Phones: `av_phone_number` +91 98849 69996 (business operations, the number shown for calls), `av_phone_number_2` +91 94421 74559 (second number, footer and Contact only). WhatsApp unchanged, +91 98400 02288.
- Commissions: paid in full once the design is confirmed (the 30% deposit is gone). Terms band item is "Payment".
- Homepage credo: "Embroidered by hand. Designed in Chennai. Made in small numbers."
- Never say "in stock", "stocked" or "held in stock". A piece is "Ready in our studio" or "kept ready in our Chennai studio".
- US dollar prices are written "US $839".
- Studio visits are booked two ways: Google Calendar (theme setting `av_calendar_url`, hidden while empty) and WhatsApp.
- Gallery: campaign 1 "Launch campaign" (Boston shoot only), campaign 2 "The Great Elephant Migration" (elephant shoot only). Never mix the two shoots in one campaign.
- Homepage hero photograph 3 is the wedding set at the studded door (`av-gal1-5.jpg`).

## Changes of 23 Nov 2026
- Footer: the four link columns stay (house, shop, orders, contact links) but their headings are not shown.
- Bag page: a bag mark beside "Your bag"; each piece has a quantity control (it was removed earlier; it is back), capped at the number held. Bag rules in `av-sections.css` are prefixed `cart-items` so they outrank the base theme's.
- Invoice (`docs/invoice/`): legal name Ananta Vastram, GSTIN from the GST certificate; no HSN column, no place of supply; thank-you line centred above the returns note.
- Studio visits: every "Book a studio visit" link (`snippets/av-visit-link.liquid`: homepage Commissions band, enquiry sections, footer "Visits by appointment") opens one pop-up (`snippets/av-visit-dialog.liquid`, rendered in `theme.liquid`) offering Google Calendar (`av_calendar_url`, hidden while empty) and WhatsApp.
- Studio visit pop-up options (23 Nov, evening): **Video call** (`av_calendar_url` = the Ananta Vastram account's one Google Calendar booking page, a 30-minute Google Meet consultation; the account's plan allows only one booking page) and **WhatsApp** for a visit in person.
- 24 Nov 2026: "The Architecture of Odisha" is renamed **Kalinga** (`/products/kalinga`; the two older addresses redirect). Gallery campaign 2 shows ten photographs (`av-campaign` takes up to twelve) and never the shell design photograph.

## Store settings as of 30 Nov 2026 (in Shopify admin, not in this repo)
- Shipping is managed under Markets → India (Shopify moved it there). Two options: **Free insured shipping** (₹0, shown as 8 to 13 business days = six to eight days to send + two to five by courier) and **Expedited insured shipping** (₹500, no stated time). The old delivery profile is no longer what checkout uses.
- Checkout: "Email me with news and offers" is never pre-ticked. Branding set through the checkout branding API (`checkoutBrandingUpsert`, profile 6034817248): a kumkum header band (`av-checkout-banner-kumkum.png`) with the ivory wordmark (`av-checkout-wordmark-ivory.png`) centred, accent and brand (button) colour kumkum, ivory background on both columns, Karla. The Basic plan refuses everything else (custom fonts such as General Sans, text and border colours, corner radius, button lettering). The upsert merges: a field left out keeps its old value, so clear one by sending null.
- A ₹0 product has no Order button by design (`av-edition-line` treats price 0 as "soon"). Test product `test-piece` is archived; test orders AV-1001 to AV-1010 are cancelled and tagged `test`.
- Open: Shiprocket needs "updated data access" (owner to approve in the app); "Razorpay COD & Magic Checkout" app is flagged incompatible with Markets shipping.
- 30 Nov 2026, product photographs: the hint reads "More →" on every device (it was "More photographs" / "Swipe for more"). On touch screens the opening nudge is off, each swipe stops at the next photograph (`scroll-snap-stop: always`) and the other photographs are fetched after page load (`av-product.js`). Staff order emails go to admin@anantavastram.com (the Yozuma owner address is switched off).
