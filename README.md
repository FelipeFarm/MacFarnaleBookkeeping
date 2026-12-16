# MacFarlane Bookkeeping and Tax Services — website build (12 pages)

Open `index.html` in a browser. No build step is needed. All pages link to each other.

## Pages
| File | Page |
|---|---|
| index.html | Homepage |
| about.html | About (story, Michael, firm policies `#policies`, community) |
| services.html | Services overview + how working with us works |
| bookkeeping.html | Bookkeeping |
| tax-preparation.html | Tax preparation (+ client checklists/forms downloads) |
| financial-statements.html | Financial statements (prepared / compiled / reviewed) |
| quickbooks-consulting.html | QuickBooks® & consulting |
| ramsey-tax-pro.html | Ramsey Tax Pro (+ downloads) |
| resources.html | Client Portal + IRS / Texas / Ramsey links |
| contact.html | The Woodlands office, hours, consultation form (`#form`) |
| privacy-policy.html | Privacy Policy |
| terms.html | Terms of Use |

- `styles.css` — shared styles, animations and mobile rules (one file for every page)
- `assets/` — logos (brand kit) and stock photos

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
Pexels, free to use, no attribution required: 8292887, 39910848, 5410081, 36733363, 7658310, 8441861, 8962452, 7658352, 7012262, 7821540, 8297016. Michael's headshot comes from the current cpamac.com team page.

## Before launch — placeholders
- **Testimonials** are SAMPLES written for layout. Replace with real reviews (with permission) or Google Business Profile reviews, then remove the "Sample" tags and the note.
- **Forms** (homepage and contact) are not wired. Connect to the GoHighLevel form/embed.
- **Download links** on tax-preparation.html (9) and ramsey-tax-pro.html (4) point to `#`. Upload the client's current files and link them (the old site's Ramsey checklists were 2024).
- **Maps** on contact.html are placeholders that link to Google Maps; swap in embeds if wanted.
- **Legal pages** have "Last updated: [Month Day, Year]" and should be reviewed by the client.

## To confirm with the client
- The team section features Michael only, while the About copy still says "team approach".
- Compiled and reviewed financial statements are attest services that normally require a licensed CPA firm. Confirm they're still offered under this brand.
- Michael's credentials (EA, MBA, real estate broker, Xero).
- Legal entity name in Privacy/Terms (old site: MacFarlane and Associates, P.C.; now MacFarlane Bookkeeping and Tax Services LLC).
- Contact email: the old Terms listed robert@cpamac2.com; the new pages use info@cpamac.com.
- Client Portal: SmartVault (cpamac.smartvault.com) vs ShareFile.
- Linda's Ramsey coach link was left out of Resources.
- The Kingwood office was removed from every page at the agency's request; only The Woodlands office is listed.
