# Ekota Youth Forum Bangladesh

Official organisation website of Ekota Youth Forum Bangladesh.

Live site (GitHub Pages): https://mdshohelranadev.github.io/ekota-youth-forum-bangladesh/

## About
Youth volunteer organisation working on voluntary blood donation, government allowance support, drug-free sports tournaments, and food relief.

## Latest update (2026-12-05)
Built on the supplied V3 file, with the 2026-12-05 preview changes:

- Top notice bar: 1 line — red "জরুরি নোটিশ" pill + notice text only.
- Hero quote as plain text (no card, no quotation marks), with a faint blood-donation camp photo watermark behind the hero.
- Navbar: site name in logo colours (একতা green, ইয়ুথ ফোরাম red, বাংলাদেশ green), subtitle "স্থাপিত : ২০১৮ • রেজি নং: XXXX" (the leading "বাংলাদেশ •" was removed from the navbar subtitle on 2026-12-06 — desktop header and mobile drawer both; the footer subtitle "বাংলাদেশ • স্থাপিত : ২০১৮" is unchanged; registration number placeholder — real number to be added later), only the red "সদস্য হোন" button, wider menu spacing and scrollspy. (Navbar name colours were swapped back to green-red-green on 2026-12-06 — desktop header and mobile drawer both.)
- Mobile menu rebuilt as a left-side drawer (slides in like a door, backdrop, scroll locked, closes on X / backdrop / link / Escape), sitting above all other elements.
- Footer: white background, black headings, no slogan line.
- Impact Stats: 4 red cards with white numbers and labels.
- Activities section: responsive filter grid on mobile and tablet.
- Human-feel editorial polish across sections (editorial labels, roster-style management rows) — same colours, same information, same section order.
- Management cards: name on top, পদ below the name, then description; all 6 cards fully center-aligned (avatar top-center, name, পদ, description, phone/Facebook icons all centered); profile pics enlarged to 112px on mobile / 128px on desktop.
- Fonts: Noto Sans Bengali is now the primary font for the whole site (letters and digits — its digits are much easier to read than Hind Siliguri's curly ones), Hind Siliguri kept as fallback. Both fonts are self-hosted: the 10 woff2 files are embedded directly in `index.html` as data URIs, so the site no longer depends on Google Fonts and Bengali text renders correctly even on slow networks. No text, values, colours or layout changed.
- Certificate: now a fixed 16:9 landscape frame (scales with width, prints landscape-only); the "ডিজিটাল যাচাইকৃত" badge was removed from inside the certificate; footer is now 2 blocks (ইস্যু তারিখ left, signature right, on one line). A small BN/EN switch above the verified certificate lets the user take the certificate in Bangla or English — format identical, prints in the selected language; the rest of the site stays Bangla.
- Hero buttons (লাল "আমাদের কার্যক্রম দেখুন" + glass "সদস্য হতে আবেদন করুন") are now identical in size — 56px high, full-width on mobile / 288px each on tablet/desktop, same text size.
- Impact Stats: the 4 red cards now have equal height and width with identical number and label sizes (labels have a fixed 2-line height, so the 2-line label no longer makes its card taller).
- All 7 remaining home sections' Main Section Name + Subtitle are now center-aligned (hero & footer untouched).
- Top notice bar: now a true single line on all screens — red "জরুরি নোটিশ" pill + notice text never wrap (fluid font size so it fits phones down to ~280px wide). Text and colours unchanged.
- Top notice is now a breaking-news marquee: the notice text scrolls right-to-left continuously on one line in a seamless loop; the red "জরুরি নোটিশ" pill stays fixed on the left, static (no flash). Hover pauses the scroll. Text, colours and bar size unchanged.
- Activities filter buttons are now all equal size — fixed 64px height (fits 2 lines) with text centred, so the 2-line "করোনাকালীন খাদ্য বিতরণ" button no longer grows taller than the rest. Grid layout, text, colours and filter behaviour unchanged.
- 3 sections removed from the home page entirely: "যে তিনিটি স্তম্ভে দাঁড়িয়ে একতা ইয়ুথ ফোরাম" (pillars), "মানুষের ভালোবাসা ও প্রশংসাপত্র" (testimonials), and "আমাদের সাথে সরাসরি যোগাযোগ করুন" (contact section). The navbar / mobile drawer "যোগাযোগ" link and the drawer "সোশ্যাল প্রুফ ও প্রশংসা" link were removed too (they only scrolled to the removed sections — there is no separate contact page). Footer contact info is kept. Home now has 7 sections besides hero & footer.
- Brand colours only: Green #25B24C, Red #EE1D23, White, Black.

Donation and Membership Application are separate pages (not on the home page): home has small link cards for both, and `#donation` / `#join` open them directly. Certificate verification (e.g. EYF-2026-1001) works on the site.

Note: the supplied V3 file is 8.6 MB because its 4 gallery photos were embedded at 1792×1344. They were resized to 1000px (quality 72 WebP) so the GitHub push would go through — `index.html` is now about 2.8 MB (the extra size vs the earlier 1.5 MB is the hero watermark photo, embedded at its original 960×553 size, plus the self-hosted fonts now embedded as data URIs). No photo, text, or feature removed. The original 8.6 MB file is kept with the user.

## Tech
Single static HTML page (`index.html`) — no build step. Open it in a browser, or serve it with any static host.

Design & Developed by Code Ghor Studio — https://codeghorstudio.com
