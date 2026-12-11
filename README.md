# Ekota Youth Forum Bangladesh

Official organisation website of Ekota Youth Forum Bangladesh.

Live site (GitHub Pages): https://mdshohelranadev.github.io/ekota-youth-forum-bangladesh/

## About
Youth volunteer organisation working on voluntary blood donation, government allowance support, drug-free sports tournaments, and food relief.

## Latest update (2026-12-11)
New on 2026-12-11:

- Membership page REDESIGNED to match the Blood Donor form: single white card, no header panel, no back button; donor-style inputs with icons, red focus ring, custom dropdown chevron, photo dropzone, green privacy note bar, big submit button, donor-style success receipt with member ID. Fields and functionality unchanged (photo mandatory, member ID generate, certificate DB add).
- Activities list UPDATED to 5 items in 3 places — hero checklist, footer "আমাদের মূল ক্ষেত্রসমূহ" list, and the Membership form activity dropdown: রক্তদান ও জরুরি মানবিক সহায়তা / সরকারি ভাতা ও সামাজিক সেবা প্রাপ্তিতে সহযোগিতা / ক্রীড়া উন্নয়ন ও মাদকবিরোধী সচেতনতামূলক কার্যক্রম / দুর্যোগকালীন ত্রাণ ও খাদ্য সহায়তা বিতরণ / সামাজিক উন্নয়ন ও মানবকল্যাণমূলক সকল কার্যক্রমে সার্বিক সেবা।
- Hero checklist: the dark green card box was REMOVED — logo, org name, subtitle and the 5 checklist items now sit directly on the hero's deep green background; checklist text is larger (~17–19%) and every label stays on a single line (fluid sizing).
- Activities filter buttons REMOVED — all 4 activity cards show together.
- Activity cards REDESIGNED: photo on top (full-width), white body with bold title, subtitle line and description, compact "বিস্তারিত" button opening a separate details page per post, 16:9 thumbnail, no pink frame, orange bottom line. The old green title banner and modal are gone.
- Gallery: slides are 16:9, the category badge is now an overlay pill inside the image's top-left corner, the lightbox shows the same 16:9 ratio as the card, and the gallery cards have a light-green border.
- Impact Stats: the 4 red cards are shorter; all 4 labels are the same size and single-line (the longest, "খাবার ও ত্রাণ সহায়তা প্রাপ্ত", fits on one line on mobile too).
- Home bottom অনুদান / সদস্য link cards trimmed: description and "পেজে যান →" text removed, icon tile background transparent, height reduced; the whole card is still a link to the Donation / Membership page.
- Mission/Vision card titles: the English "(Mission)" / "(Vision)" removed — the titles are now just "আমাদের মিশন" / "আমাদের ভিশন".
- Gallery photos compressed for the push: the 4 unique photos (1792×1344, each embedded 4 times across gallery/lightbox/activity cards/details pages) resized to 1000×750 WebP quality 72 and re-inlined, so the file stays under the push size limit. No photo was removed. `index.html` is now about 4.4 MB.

## 2026-12-07
New on 2026-12-07:

- Certificate MOVED OFF the home page: the certificate verify section is no longer on home — it is now a separate Certificate page (same showPage pattern as Donation/Membership/Notices, with back button). Navbar "সার্টিফিকেট" opens it; verify, QR scan and ?cert= links (e.g. ?cert=EYF-2026-1001) land on the certificate page and auto-verify. The gold ornate A4 Landscape certificate design is unchanged. Home now has 7 sections besides hero & footer.
- Blood Donor registration form ADDED: a separate Blood Donor page (#blood-donor) with fields — full name, active mobile, blood group (8 options), district (separate field), current address/area, last donation date, ready to donate yes/no, optional photo (live preview). Success receipt shows name, blood group, district, readiness and last donation date only — NO phone/address on the receipt.
- Blood section now has 2 EQUAL-SIZE button cards below the group-wise counts (desktop side-by-side, mobile stacked, same height & width): red "জরুরী রক্তের জন্য কল করুন" + 01617888120 (tel link) and green "রক্তদাতা হিসাবে নিবন্ধন করুন" (opens the donor form page). The donor form page has NO back button ("হোমে ফিরুন" removed from this page only; other pages keep theirs) and NO header panel — only the form in a white card.
- Donor data is ADMIN-ONLY by decision: no public donor list/directory anywhere on the site; the Blood section keeps group-wise counts only. Backend does not exist yet — form submission is front-end demo like Membership (no server save); sending/storing donor data to admin is a later step.
- Gallery photos compressed for the push: the 4 unique gallery photos (1792×1344) resized to 1000×750 WebP quality 72 and re-inlined, so the file stays under the push size limit. No photo was removed.

## 2026-12-06
Built on the supplied V3 file, with the 2026-12-05 and 2026-12-06 preview changes. New on 2026-12-06:

- Notice Board section added below the Gallery section (before Certificate): white card, green document icon + "নোটিশ বোর্ড" heading, 3 sample notices (green dot, Bengali-digit date, red "নতুন" pill, chevron, divider), green "সকল নোটিশ দেখুন →" button opens a full Notices page (same showPage pattern as Donation/Membership, with back button). Sample notices to be replaced with real ones when supplied. Home now has 8 sections besides hero & footer.
- Management cards: the Call (phone) and Facebook icons were TOTALLY REMOVED from all 6 cards — cards now show only avatar, name, পদ, description.
- Gallery is now a slider: 6 photos, one per slide, 4s autoplay, clickable indicator dots (active dot is a green #25B24C pill), hover/focus pauses autoplay, mobile swipe, click still opens the lightbox (a swipe never opens it), autoplay off under prefers-reduced-motion.
- Section descriptions removed + titles single-line: the description paragraph under every home section's main title is gone (subtitle label + main title stay); each main title is now single-line via a fluid clamp() font (desktop 36px unchanged, font shrinks on small phones to fit one line).
- Certificate REDESIGNED AGAIN to match a NEW user-supplied reference image (supersedes the earlier green design — green border, red corner brackets, blue seal, parliament watermark are all gone): gold ornate design — cream/ivory background with faint wavy lines, gold double border + gold corner flourishes, logo with gold swirls, dark green org name + cert number, body ("এই মর্মে প্রত্যয়ন করা যাচ্ছে যে," + big dark green name + all-black description), QR code top-right (no label under it; scans to the live verify page with the cert number, auto-verifies via ?cert=EYF-2026-1001; QR renders via the qrcodejs 1.0.0 CDN library), bottom left signature + gold line + issue date, center blank GOLD round rosette seal, right signature + gold line + "সভাপতি ও সাধারণ সম্পাদক". Paper: A4 Landscape — frame ratio 297/210, print @page A4 landscape (NOT 16:9 anymore). Still absent: the red "সার্টিফিকেট অব অ্যাপ্রিসিয়েশন • ভেরিফায়েড" label, the certificate BN/EN switch (certificate is Bangla only), and the QR label (QR itself kept). Verify EYF-2026-1001 works; print landscape, only the certificate prints.
- Certificate bottom-corner flourish fix: the bottom gold flourishes were covering the footer text ("২৬ মার্চ ২০২৬" left, "একতা ইয়ুথ ফোরাম বাংলাদেশ" right); the flourishes were made smaller and tucked into the corners so both lines are fully readable.
- Hero buttons highlighted (2026-12-06 evening): the red "আমাদের কার্যক্রম দেখুন" button first got a soft red glow shadow and the glass "সদস্য হতে আবেদন করুন" button a denser background + stronger border + blur/shadow so it stands out over the hero watermark; the glass button also got a user-pen icon left of its text (the red button keeps its layers icon). Then, at the user's request, the glow/shadow behind both buttons was removed (box-shadow: none on both hero buttons incl. hover) — the glass button's dense background + strong border + blur are kept. Size, text and colours of both buttons unchanged (56px high, full-width on mobile / 288px each on tablet/desktop).

Earlier changes:

- Top notice bar: 1 line — red "জরুরি নোটিশ" pill + notice text only.
- Hero quote as plain text (no card, no quotation marks), with a faint blood-donation camp photo watermark behind the hero.
- Navbar: site name in logo colours (একতা green, ইয়ুথ ফোরাম red, বাংলাদেশ green), subtitle "স্থাপিত : ২০১৮ • রেজি নং: XXXX" (the leading "বাংলাদেশ •" was removed from the navbar subtitle on 2026-12-06 — desktop header and mobile drawer both; the footer subtitle "বাংলাদেশ • স্থাপিত : ২০১৮" is unchanged; registration number placeholder — real number to be added later), only the red "সদস্য হোন" button, wider menu spacing and scrollspy. (Navbar name colours were swapped back to green-red-green on 2026-12-06 — desktop header and mobile drawer both.)
- Mobile menu rebuilt as a left-side drawer (slides in like a door, backdrop, scroll locked, closes on X / backdrop / link / Escape), sitting above all other elements.
- Footer: white background, black headings, no slogan line.
- Impact Stats: 4 red cards with white numbers and labels.
- Activities section: responsive filter grid on mobile and tablet.
- Human-feel editorial polish across sections (editorial labels, roster-style management rows) — same colours, same information, same section order.
- Management cards: name on top, পদ below the name, then description; all 6 cards fully center-aligned (avatar top-center, name, পদ, description); profile pics enlarged to 112px on mobile / 128px on desktop. (The Call + Facebook icons were later removed from all 6 cards on 2026-12-06 — see above.)
- Fonts: Noto Sans Bengali is now the primary font for the whole site (letters and digits — its digits are much easier to read than Hind Siliguri's curly ones), Hind Siliguri kept as fallback. Both fonts are self-hosted: the 10 woff2 files are embedded directly in `index.html` as data URIs, so the site no longer depends on Google Fonts and Bengali text renders correctly even on slow networks. No text, values, colours or layout changed.
- Certificate: A4 landscape frame (297/210, scales with width, prints A4 landscape-only); the "ডিজিটাল যাচাইকৃত" badge was removed from inside the certificate; footer is now 2 blocks (ইস্যু তারিখ left, signature right, on one line). (Redesigned twice 2026-12-06 to match the supplied reference images — latest is the gold A4 design, see above; the BN/EN switch is gone, certificate is Bangla only.)
- Hero buttons (লাল "আমাদের কার্যক্রম দেখুন" + glass "সদস্য হতে আবেদন করুন") are now identical in size — 56px high, full-width on mobile / 288px each on tablet/desktop, same text size.
- Impact Stats: the 4 red cards now have equal height and width with identical number and label sizes (labels have a fixed 2-line height, so the 2-line label no longer makes its card taller).
- All home sections' Main Section Name + Subtitle are now center-aligned (hero & footer untouched). (Section description paragraphs were later removed on 2026-12-06 — see above.)
- Top notice bar: now a true single line on all screens — red "জরুরি নোটিশ" pill + notice text never wrap (fluid font size so it fits phones down to ~280px wide). Text and colours unchanged.
- Top notice is now a breaking-news marquee: the notice text scrolls right-to-left continuously on one line in a seamless loop; the red "জরুরি নোটিশ" pill stays fixed on the left, static (no flash). Hover pauses the scroll. Text, colours and bar size unchanged.
- Activities filter buttons are now all equal size — fixed 64px height (fits 2 lines) with text centred, so the 2-line "করোনাকালীন খাদ্য বিতরণ" button no longer grows taller than the rest. Grid layout, text, colours and filter behaviour unchanged.
- 3 sections removed from the home page entirely: "যে তিনিটি স্তম্ভে দাঁড়িয়ে একতা ইয়ুথ ফোরাম" (pillars), "মানুষের ভালোবাসা ও প্রশংসাপত্র" (testimonials), and "আমাদের সাথে সরাসরি যোগাযোগ করুন" (contact section). The navbar / mobile drawer "যোগাযোগ" link and the drawer "সোশ্যাল প্রুফ ও প্রশংসা" link were removed too (they only scrolled to the removed sections — there is no separate contact page). Footer contact info is kept. Home now has 8 sections besides hero & footer (a Notice Board section was added below Gallery on 2026-12-06).
- Brand colours only: Green #25B24C, Red #EE1D23, White, Black.

Donation and Membership Application are separate pages (not on the home page): home has small link cards for both, and `#donation` / `#join` open them directly. Certificate verification (e.g. EYF-2026-1001) works on the site.

Note: the supplied V3 file is 8.6 MB because its 4 gallery photos were embedded at 1792×1344. They were resized to 1000px (quality 72 WebP) so the GitHub push would go through — `index.html` is now about 4.4 MB (the 4 photos are embedded 4 times each across gallery, lightbox, activity cards and details pages; the extra size vs the earlier 1.5 MB is also the hero watermark photo, embedded at its original 960×553 size, plus the self-hosted fonts now embedded as data URIs and the certificate's gold ornament graphics). No photo, text, or feature removed. The original 8.6 MB file is kept with the user.

## Tech
Single static HTML page (`index.html`) — no build step. Open it in a browser, or serve it with any static host.

Design & Developed by Code Ghor Studio — https://codeghorstudio.com
