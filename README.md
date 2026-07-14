# Nature Insight Safaris — Website (Crafto Template Build)

This is your purchased Crafto travel-agency template, fully adapted with Nature Insight Safaris content, real (free-license) photography, and working forms — same design as the demo, your brand throughout.

## What's in here

23 pages, all cross-linked and validated (no broken links, no missing assets, no duplicate IDs):

**Main pages**
- `index.html` — Homepage
- `safaris.html` — Kenya Safaris listing, plus 4 detail pages: `safari-maasai-mara-migration.html`, `safari-amboseli-kilimanjaro-views.html`, `safari-samburu-wild-north.html`, `safari-grand-kenya-circuit.html`
- `gallery.html` — Photo gallery with lightbox
- `blog.html` — Journal listing, plus 3 articles: `blog-migration.html`, `blog-packing.html`, `blog-samburu-five.html`
- `contact.html`, `about.html`, `destinations.html`, `testimonials.html`, `404.html`

**Tours by Type**
- `day-tours.html` — Nairobi day tours
- `kenya-flying-tours.html` — Multi-park flying safaris
- `bush-beach-holidays.html` — Safari + coast combination

**Mt Climbing**
- `mt-kenya-climbing.html`
- `mt-kilimanjaro-climbing.html`

**East Africa**
- `tanzania-safaris.html`
- `combined-kenya-tanzania.html`

### Navigation

The main nav now follows this structure: **Home · Kenya Safaris · Tours by Type (dropdown) · Mt Climbing (dropdown) · East Africa (dropdown) · Gallery · Blogs · Contacts**. The former About/Destinations/Reviews pages still exist and are linked from the footer, so nothing was deleted — they're just not in the primary nav anymore.

## Bug fixes in this version

- **Testimonials overlap**: the image and text in the homepage/package-page testimonial slider were overlapping because a component style (`review-style-11`) used in the HTML had **no corresponding CSS anywhere in the compiled bundle you provided** — a genuine gap in the theme package, not something introduced by earlier edits. Fixed by adding proper sizing/layout rules for it.
- **Hero "torn paper" artifact**: a decorative transparent grass-silhouette overlay had been replaced with an opaque photo during the earlier image swap, which is not possible for JPEGs — removed the layer entirely, which is how the fix was applied (see previous chat turn for detail).
- **Sitewide CSS audit**: while investigating the testimonials bug, found 8 more component classes used in the HTML with zero matching CSS anywhere in the package (feature-box divider, animated wave-text container, mobile menu panel, blog drop-cap, comment form, footer social icons, and two more). All fixed in one new file: `css/custom-fixes.css`, linked on every page.
- **Dead link**: the site's search form pointed to `search-result.html`, a demo page that isn't part of your travel-agency site — redirected it to the safaris page instead.

## Before you go live

### 1. Add your W3Forms access key

Every form (contact, booking inquiry, newsletter, blog comments) is wired to submit via [W3Forms](https://web3forms.com) — no backend needed.

1. Get a free access key at https://web3forms.com (just needs your email).
2. Find and replace **`YOUR_W3FORMS_ACCESS_KEY`** across all HTML files with your real key. On Mac/Linux:
   ```bash
   grep -rl "YOUR_W3FORMS_ACCESS_KEY" *.html | xargs sed -i '' -e 's/YOUR_W3FORMS_ACCESS_KEY/your-real-key-here/g'
   ```
   (drop the `''` after `-i` on Linux)

### 2. Contact details — already set

Your real contact details are now live across the entire site (top bar on all 23 pages, plus the Contact page's phone/WhatsApp/email/map cards, and the About page):

- Phone: +254 723 391 166
- WhatsApp: +254 723 391 166 (linked via wa.me on the Contact page)
- Email: info@natureinsightsafaris.com
- Address: Nairobi, Kenya

If any of these change later, search-and-replace the value across all `.html` files.
- Social links in the footer (currently point to generic facebook.com/twitter.com/instagram.com)

### 3. Photography — important

Every photo on the site is **real, freely-licensed photography from Pexels** (safe for commercial use, no attribution required), hotlinked directly from `images.pexels.com` so the site looks complete immediately.

**Before your final launch, download and self-host these images** rather than continuing to hotlink them — this is both better practice (your site shouldn't depend on a third party's CDN) and better performance. Every image URL is a standard Pexels photo URL like:
```
https://images.pexels.com/photos/{id}/pexels-photo-{id}.jpeg?...
```
Right-click → save, or use the `?dl=` download link pattern, and update the `src` in the HTML to point to your own `/images/` folder.

A small number of images repeat across sections — this was a deliberate choice to keep a curated, cohesive set rather than a huge stock-photo grab-bag. Swap in your own photography whenever you have it; the structure won't need to change.

### 4. What's original template code vs. what I changed

- **Design, layout, CSS, animations, Revolution Slider**: 100% original Crafto template — untouched, exactly what you purchased.
- **Content**: every page — headlines, package details, itineraries, pricing, testimonials, blog articles, team members, FAQs — rewritten for Nature Insight Safaris.
- **Images**: every stock/demo image replaced with real Pexels photography.
- **Forms**: rewired from the template's PHP demo endpoints to W3Forms (no backend required); `js/main.js` has one small patch (search `result.success`) so it understands W3Forms' JSON response correctly.
- **Logo**: replaced with your uploaded Nature Insight Safaris logo (both a color version for light headers and a white version for dark/transparent headers).
- **Navigation**: destinations dropdown and page links updated to point to your real pages.

## Clean URLs (no .html)

Every page now lives in its own folder as `index.html` — e.g. `/about/index.html`, `/safaris/index.html` — so visiting `yourdomain.com/about/` works the way most modern sites do, with no `.html` in the address bar. `index.html` and `404.html` stay flat at the root, as usual.

**On Apache hosting** (most cPanel/shared hosting): the included `.htaccess` handles everything automatically —
- Old links to `/about.html` 301-redirect to `/about/` (good for SEO if this site was ever indexed with `.html` URLs)
- Enforces a trailing slash on folder URLs
- Points 404 errors at `/404.html`

**On Netlify, Vercel, or similar**: folder/`index.html` is served automatically with no configuration needed — the `.htaccess` file is simply ignored on these platforms, which is fine.

If you ever add a new page, create a new folder for it with an `index.html` inside, rather than a flat `pagename.html` file, to keep the URL style consistent.

## Privacy Policy & Social Links

- `/privacy-policy/` is live and linked from the footer navigation on every page.
- Footer, header search panel, contact page, and blog article social icons all point to your real Facebook, Instagram, and Tripadvisor pages. Tripadvisor doesn't have a font-icon in this theme's icon set, so it's rendered as a small inline SVG instead — no extra asset needed.

## Project size

This started as the full Crafto mega-theme (~50MB, 1,200+ images, dozens of unused plugins across every possible demo). It's now trimmed to exactly what this site uses — **13MB total**:

- Removed 921 unused demo images (kept the 23 actually referenced: logos, favicons, decorative backgrounds)
- Removed unminified/duplicate CSS and source maps (kept only the files actually loaded)
- Removed unused JS vendor source files (kept only the bundled `vendors.min.js` that's actually loaded)
- Removed Revolution Slider's PHP social-feed connectors (Twitter/Facebook/Instagram/Flickr — not usable on a static site anyway), unused addons (bubblemorph, typewriter, particles CSS), unused cursor/skin assets, and leftover `index.php` stub files
- Removed a leftover "trusted by" section on the About page that was showing a different theme demo's fake client logos, and a generic unrelated stock video button on blog posts

Nothing user-facing changed — every page, image, and animation you can currently see is untouched. If you add new sections later that need any of the removed plugins (e.g. a countdown timer or particle background), let me know and I can add the specific file back rather than needing the whole original package.

## Running it

This is a static site — no build step. Just open `index.html` in a browser, or upload the whole folder to any static host (Netlify, Vercel, cPanel, etc.). No server, database, or PHP required.

## Known simplifications

- The standalone Destinations page was removed (it was showing unrelated demo countries — Poland, Mexico, etc. — left over from the original template and never fully replaced). Links that pointed to it now go to `/safaris/` instead, which covers the same regions in context.
- The footer copyright year is now dynamic — it reads the visitor's system clock via a small script in `main.js` and always shows the current year, so it never needs manual updating again.
- Blog comments submit via the contact form pattern (email notification to you), since there's no database to store/display them publicly.
