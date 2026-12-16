# MacFarlane Bookkeeping and Tax Services — website build (11 pages)

Open `index.html` in a browser. No build step is needed. All pages link to each other.

## Pages
| File | Page |
|---|---|
| index.html | Homepage |
| about.html | About (story, Michael, firm policies `#policies`, community) |
| services.html | Services overview + how working with us works |
| bookkeeping.html | Bookkeeping |
| tax-preparation.html | Tax preparation (+ client checklists/forms downloads) |
| financial-statements.html | Prepared financial statements |
| quickbooks-consulting.html | QuickBooks® & consulting |
| resources.html | Client Portal, checklists & forms, helpful links, partners & tools |
| contact.html | The Woodlands office, hours, consultation form (`#form`) |
| privacy-policy.html | Privacy Policy |
| terms.html | Terms of Use |

- `styles.css` — shared styles, animations and mobile rules (one file for every page)
- `assets/` — logos (brand kit) and stock photos
- `downloads/` — 4 branded, fillable PDF checklists (personal tax, self-employment tax, business tax return, business client contact form)

## Brand
- Fonts: DM Serif Display + Montserrat (Google Fonts).
- Colors: Deep Plum #412C40, Terracotta #BA806B, Off-white #FAF8F4, Soft Sand #E9DDCF. Small terracotta text uses #8F5741 for contrast.
- Per the brand kit, public copy avoids "CPA" and "Accountant".

## How it works (CSS only, no JavaScript)
- Hero carousel: 4 slides crossfade every 6 seconds.
- Scroll reveals, sticky services column and parallax use CSS scroll-driven animations (Chrome, Edge, recent Safari); other browsers just show the content.
- Testimonials marquee: the set is duplicated (second copy aria-hidden) and slides -50%. Edit both copies when changing reviews.
- Mobile (760px and below): tap-to-open menu (checkbox toggle), stacked layouts, 16px form fields.
- Everything animated turns off for visitors with reduced motion enabled.

## Photos
Pexels, free to use, no attribution required: 8292887, 39910848, 5410081, 36733363, 7658310, 8441861, 8962452, 7658352, 7012262, 7821540, 8297016. Michael's headshot is the new portrait supplied by the client.

## Before launch — placeholders
- **Testimonials** are SAMPLES written for layout. Replace with real reviews (with permission) or Google Business Profile reviews, then remove the "Sample" tags and the note.
- **Forms** (homepage and contact) are not wired. Connect to the GoHighLevel form/embed.
- **Download links**: the 4 new checklists are live in `downloads/`. The 7 other forms on tax-preparation.html still point to `#` until the client sends the files.
- **Referral partner** link on resources.html is a placeholder (`#`) until Mike sends it.
- **Maps** on contact.html are placeholders that link to Google Maps; swap in embeds if wanted.
- **Legal pages** have "Last updated: [Month Day, Year]" and should be reviewed by the client.

## To confirm with the client
- The team section features Michael only, while the About copy still says "team approach".
- Michael's credentials (EA, MBA, real estate broker, Xero).
- Legal entity name in Privacy/Terms (old site: MacFarlane and Associates, P.C.; now MacFarlane Bookkeeping and Tax Services LLC).
- Contact email: the old Terms listed robert@cpamac2.com; the new pages use info@cpamac.com.
- Client Portal: SmartVault (cpamac.smartvault.com) vs ShareFile.
- The Kingwood office was removed from every page at the agency's request; only The Woodlands office is listed.
- Ramsey Tax Pro is off the menu and out of this build until Mike is certified. The page draft is kept on the design canvas. A plain link to Ramsey Solutions stays on Resources.
- The financial statements service is now "prepared financial statements" everywhere; compiled and reviewed statements are described as prepared for the licensed firm that performs the review.
