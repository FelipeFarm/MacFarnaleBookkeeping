# MacFarlane Bookkeeping and Tax Services — website build (12 pages)

Open `index.html` in a browser. No build step is needed. All pages link to each other.

## Pages
| File | Page |
|---|---|
| index.html | Homepage |
| about.html | About (story, Michael, firm policies `#policies`, community) |
| services.html | Services overview + how working with us works |
| bookkeeping.html | Bookkeeping (flagship service) |
| tax-preparation.html | Tax Preparation and Planning (+ client checklists/forms downloads) |
| financial-statements.html | Prepared Financial Statements |
| quickbooks-consulting.html | QuickBooks® & Consulting |
| business-compliance.html | Business Compliance (one business compliance checklist) |
| resources.html | Client Portal, checklists & forms, helpful links, partners & tools |
| contact.html | The Woodlands office, hours (Mon–Fri 9:00 AM – 5:30 PM), in person / phone / Zoom, consultation form (`#form`) |
| privacy-policy.html | Privacy Policy |
| terms.html | Terms of Use |

- `styles.css` — shared styles, animations and mobile rules (one file for every page)
- `assets/` — logos (brand kit) and stock photos
- `downloads/` — 6 branded, fillable PDFs: a tax checklist for each entity type (personal / Form 1040, sole proprietor / Schedule C, partnership & LLC / Form 1065, S corporation / Form 1120-S, C corporation / Form 1120) plus the business client contact form

## Brand
- Fonts: DM Serif Display + Montserrat (Google Fonts).
- Colors: Deep Plum #412C40, Terracotta #BA806B, Off-white #FAF8F4, Soft Sand #E9DDCF. Small terracotta text uses #8F5741 for contrast.
- Per the brand kit, public copy avoids "CPA" and "Accountant".

## How it works (CSS only, no JavaScript)
- Hero carousel: 4 slides crossfade every 6 seconds.
- Scroll reveals, sticky services column and parallax use CSS scroll-driven animations (Chrome, Edge, recent Safari); other browsers just show the content.
- Mobile (760px and below): tap-to-open menu (checkbox toggle), stacked layouts, 16px form fields.
- Everything animated turns off for visitors with reduced motion enabled.
- Body and supporting text is fully justified with automatic hyphenation (`p` and `.jt` in styles.css).

## Photos
Pexels, free to use, no attribution required: 8292887, 39910848, 5410081, 36733363, 7658310, 8441861, 8962452, 7658352, 7012262, 7821540, 8297016. Michael's headshot is the new portrait supplied by the client.

## Before launch — placeholders
- **Reviews**: the homepage reviews section embeds the GoHighLevel Reputation review widget (kFs8kPAN2yGfIoue6zDf). It loads live reviews from reputationhub.site and resizes itself; manage which reviews show in GHL > Reputation.
- **Forms** (homepage and contact) are not wired. Connect to the GoHighLevel form/embed.
- **Download links**: the 6 checklists and forms are live in `downloads/`. The 7 other forms on tax-preparation.html still point to `#` until the client sends the files.
- **Maps** on contact.html are placeholders that link to Google Maps; swap in embeds if wanted.
- **Partners & tools** on resources.html: MacFarlane Realty, Mark V and Mike's QuickBooks referral link point to `#` until their URLs arrive.
- **QuickBooks ProAdvisor program name**: swap in the new name when Mike sends it (January). It appears in the homepage trust strip and on quickbooks-consulting.html ("QuickBooks® Advanced Certified ProAdvisors®").
- **Legal pages** have "Last updated: [Month Day, Year]" and should be reviewed by the client.

## To confirm with the client
- Business Compliance page copy (deadlines and items) is a draft; Mike should confirm what applies to his clients.
- Payroll is no longer offered and is removed from the service copy. The tax checklists still ask for W-2s and Forms 941/940 because the returns need them.
- Michael is listed as Founder and Owner with 35+ years of experience.
- The team section features Michael only, while the About copy still says "team approach".
- Michael's credentials (EA, MBA, real estate broker, Xero).
- Legal entity name in Privacy/Terms (old site: MacFarlane and Associates, P.C.; now MacFarlane Bookkeeping and Tax Services LLC).
- Contact email: the old Terms listed robert@cpamac2.com; the new pages use info@cpamac.com.
- Client Portal: SmartVault (cpamac.smartvault.com) vs ShareFile.
- The Kingwood office was removed from every page at the agency's request; only The Woodlands office is listed.
- Ramsey Tax Pro is off the menu and out of this build until Mike is certified. The page draft is kept on the design canvas. A plain link to Ramsey Solutions stays on Resources.
- The financial statements service is now "prepared financial statements" everywhere; compiled and reviewed statements are described as prepared for the licensed firm that performs the review.
