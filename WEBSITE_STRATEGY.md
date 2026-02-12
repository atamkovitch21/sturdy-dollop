# ELV Home Buyers — Website, SEO, PPC, and Implementation Blueprint

## 1) Full Website Structure
- Homepage (Primary PPC landing page): `index.html`
- Get My Cash Offer: `get-my-cash-offer.html`
- About Us: `about.html`
- Reviews & Seller Success Stories: `reviews.html`
- How It Works: `how-it-works.html`
- FAQ: `faq.html`
- Contact: `contact.html`
- Legal:
  - Privacy Policy: `privacy-policy.html`
  - Terms of Use: `terms-of-use.html`
  - Disclosures: `disclosures.html`
- Conversion follow-up:
  - Thank You Page: `thank-you.html`
- SEO expansion page template:
  - City Landing Page Template: `city-landing-template.html`

## 2) Homepage Copy & Mobile-First Layout Guidance
- Above the fold must include:
  - H1 with seller-intent phrase
  - Trust badges (local, no-obligation, no hidden fees)
  - Primary CTA (form + call)
  - Fast reassurance message for older sellers and distressed sellers
- Mobile-first guidance:
  - Keep hero text to <= 4 short paragraphs
  - One primary CTA sticky button: “Get My Cash Offer”
  - Tap-to-call in header
  - Form in single column with minimum required fields first

## 3) Local SEO Strategy
### Primary keywords
- sell my house fast [city]
- we buy houses [city]
- cash home buyers [city]
- local home buyer [city]
- sell house as-is [city]

### Secondary keywords
- no repairs home sale [city]
- avoid foreclosure sell house fast [city]
- sell inherited house [city]
- landlord selling rental property [city]
- cash offer for house [city]

### Long-tail high intent phrases
- how to sell a house that needs repairs in [city]
- best way to sell inherited property fast in [city]
- can I sell my tenant occupied house for cash in [city]
- no commission cash home buyer near me

### Meta title + meta description map
- Home: Sell Your House Fast in Your Area | ELV Home Buyers
- Cash Offer: Get My Cash Offer | ELV Home Buyers
- About: About ELV Home Buyers
- Reviews: Reviews & Seller Success Stories | ELV Home Buyers
- How It Works: How It Works | ELV Home Buyers
- FAQ: FAQ | ELV Home Buyers
- Contact: Contact ELV Home Buyers
- Privacy: Privacy Policy | ELV Home Buyers
- Terms: Terms of Use | ELV Home Buyers
- Disclosures: Disclosures | ELV Home Buyers

### Internal linking strategy
- Homepage links to all core pages in nav + body sections.
- Reviews links back to Offer page.
- FAQ links to Contact and Offer page.
- How It Works links to Disclosures + Offer page.
- Every page links legal pages in footer.

### Core Web Vitals checklist
- Compress images to WebP/AVIF.
- Defer non-critical JS; avoid heavy frameworks for landing pages.
- Preload primary font; use system fallback.
- Keep above-the-fold CSS lean.
- Use CDN + caching + Brotli compression.

### Google Business Profile optimization checklist
1. Exact NAP consistency with website footer.
2. Primary category: “Real Estate Consultant” or local equivalent.
3. Service areas by city/ZIP.
4. Add offer-focused service descriptions.
5. Weekly posts (seller tips + case outcomes).
6. Upload team/local photos.
7. Collect and respond to reviews.
8. Add UTM-tagged website link.

## 4) PPC Conversion Strategy
- Landing-page structure for Quality Score:
  1. Keyword-matching headline (Sell House Fast in [City]).
  2. Value stack (as-is, no fees, timeline control).
  3. Trust signals (reviews, local positioning, compliance disclosures).
  4. Short form + click-to-call.
  5. Objection handling FAQs.
- CTA placement:
  - Header call button
  - Hero form submit button
  - Mid-page CTA
  - Bottom CTA block
- Call tracking integration notes:
  - Use DNI via CallRail/WhatConverts.
  - Separate PPC vs organic tracking numbers.
  - Fire call conversion at >=60 sec call duration.
- Form vs call logic:
  - Mobile PPC traffic: prioritize tap-to-call + short form.
  - Desktop and organic: balanced form-first with call secondary.
- Thank-you page conversion strategy:
  - Confirm submission
  - Set expectations (“we call shortly”)
  - Present alternate phone CTA
  - Fire Google Ads conversion and GA4 event `lead_submit`

## 5) Seller Web Forms (Detailed)
### Short form (PPC)
1. Name
2. Property address
3. Phone
4. Email (optional)
5. Submit

### Long form (qualification)
1. Name
2. Phone
3. Email
4. Property address
5. Owner status
6. Property type
7. Occupancy status
8. Condition
9. Mortgage balance range
10. Timeline
11. Desired net amount (optional)
12. Additional notes
13. Consent checkbox + submit

### Compliance language (TCPA style baseline)
“By submitting this form, you agree that ELV Home Buyers may contact you at the phone number and email provided (including via autodialed calls and text messages) regarding your property inquiry. Consent is not a condition of any purchase or sale. Message and data rates may apply.”

### Post-submission thank-you copy
- Headline: “Thank You — Your Request Was Received.”
- Body: “A local specialist will contact you shortly. If urgent, call us now.”
- Bullet prep list: repairs, occupancy, timeline.

## 6) Trust & Credibility Elements
- Place trust row directly beneath hero headline.
- Place review stars and testimonials above fold on mobile (at least one).
- Use “Local buyers”, “No obligation”, “No hidden fees”.
- BBB note: only show badge when truly accredited and active.

## 7) Homeowner-Preferred Attributes Integrated
Top decision attributes integrated into copy and layout:
- Speed
- Certainty
- Transparency
- No pressure
- Fair offers
- Clear communication
- Professional appearance
- Local credibility

## 8) Design Direction
- Clean, modern, neutral palette (blue/gray/white with modest green CTA)
- Generous whitespace, readable typography
- No hype language or flashy animations
- Conversion-focused hierarchy and clear sectioning

## 9) Power-Up Instructions (GoDaddy + Analytics + Tracking)
1. Point domain DNS to hosting provider (A record / CNAME as required).
2. Recommended platform:
   - WordPress + lightweight theme (best for long-term SEO scale), or
   - Webflow (best for speed/control), or
   - GoDaddy builder (quickest but less scalable).
3. Enable SSL in hosting panel; force HTTPS.
4. Enable caching + compression + CDN.
5. Install GA4 (`G-XXXX`) via GTM.
6. Install Google Tag Manager sitewide.
7. Configure events:
   - `lead_submit`
   - `click_to_call`
   - `thank_you_view`
8. Link GA4 and Google Ads.
9. Add conversion tags (form submit and qualified calls).
10. Create XML sitemap and submit in Search Console.
11. Verify index coverage and page experience.

## 10) Bonus Assets
### PPC ad copy examples
- **Ad 1:**
  - Headline 1: Sell Your House Fast in [City]
  - Headline 2: Cash Offer in 24 Hours
  - Headline 3: No Repairs or Commissions
  - Description: Local, trusted home buyers. Sell as-is and close on your timeline. No pressure, no obligation.
- **Ad 2:**
  - Headline 1: We Buy Houses As-Is
  - Headline 2: Local Home Buyer in [City]
  - Description: Inherited house? Tired landlord? Get a fair cash offer and choose your closing date.

### Objection FAQ examples
- “Will your offer be lower than listing with an agent?”
- “Can I leave unwanted items in the house?”
- “What if I am behind on payments?”
- “Can I sell if the home has title issues?”

### Local city page template notes
- Replace [City, ST] in title/H1/body.
- Add city-specific pain points and zip codes served.
- Embed map and local testimonials where available.
