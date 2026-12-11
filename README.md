# XBOTT – Shopify theme sections (from the Figma design)

This adds the XBOTT design to any **Online Store 2.0** theme (Dawn, Sense, Refresh, etc.).
Every text, image, colour and link can be edited in the theme editor, so you don't need to touch the code again.

## What's inside
assets/xbott.css                 – all styles (Poppins font, colours, responsive layout)
snippets/xb-icon.liquid          – line icons used across the sections
sections/xb-header.liquid        – announcement bar + header (put it in the Header group)
sections/xb-footer.liquid        – footer with large "X-BOTT" text + newsletter (Footer group)
sections/xb-hero.liquid          – hero banner with price and 4 feature icons
sections/xb-product-intro.liquid – "Meet the X1 Pro" with colour switch
sections/xb-bento-features.liquid– feature tiles (display, battery, AI bot, sports, health, camera)
sections/xb-explore-features.liquid – interactive "Explore X1 Pro" feature picker
sections/xb-highlight-slider.liquid – sideways-scrolling cards (Every Step Counts / Daily Tasks)
sections/xb-feature-cards.liquid – "Their Little Adventures" 2×2 cards
sections/xb-split-banner.liquid  – "A Little Call Can Make a Big Difference"
sections/xb-reviews.liquid       – review slider with dots
sections/xb-trust-bar.liquid     – Free shipping / Secure payments / Support / Returns
sections/xb-main-product.liquid  – product page: gallery, price, colour pills, qty, Order Now, accordions
sections/xb-watch-faces.liquid   – "Choose a Watch face" showcase
sections/xb-cta-strip.liquid     – "Meet Your Child's Smart AI Companion!"
sections/xb-faq.liquid           – 2-column FAQ (adds Google FAQ rich-result data)
templates/index.xbott.json       – homepage layout, in the same order as the Figma
templates/product.xbott.json     – product page layout, in the same order as the Figma

## How to install (about 10 minutes)
1. Shopify admin → Online Store → Themes → on your theme click "…" → **Duplicate** (work on the copy).
2. On the copy click "…" → **Edit code**.
3. Upload each file to the folder with the same name:
   - Assets → "Add a new asset" → upload xbott.css
   - Snippets → "Add a new snippet" → name it xb-icon → paste the file contents
   - Sections → "Add a new section" → use the exact file name (e.g. xb-hero) → paste the contents. Repeat for every section.
   - Templates → "Add a new template" → type **product**, name **xbott** → paste product.xbott.json.
     For the homepage, open templates/index.json and replace its contents with index.xbott.json
     (or create a page template the same way and assign it).
4. Open **Customize**:
   - Header group: add "XBOTT Header" (hide the theme's own header), upload the logo, choose the menu.
   - Footer group: add "XBOTT Footer" and choose the two menus.
   - Homepage: upload the watch/product images into each section (transparent PNG or WebP works best).
5. Products → your X1 Pro product → right side "Theme template" → choose **xbott**.
6. Check it on desktop and mobile, then **Publish** the theme copy.

## Images to export from Figma
Export these from Figma (2x, PNG with transparent background) and upload them in the theme editor:
hero watches + robot, intro watch on podium (blue and pink), each feature-tile image,
one watch image per "Explore" feature, the phone mock-ups, the feature-card images,
the split-banner watches, round watch-face images, CTA-strip watches, and the logo.

## Notes
- Product colours: name the variant option "Color" with values "Ocean Blue" / "Blush Pink".
  Dot colours come from the option swatches in Shopify admin, or the "Colour dots" setting in the product section.
- Reviews and FAQ answers are placeholders: replace them with real customer reviews and real answers before going live.
- Price, compare-at price and "% Off" come from the product automatically.
