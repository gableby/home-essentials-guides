---
layout: default
title: "Open Data: Catalog Structure, Brand Facts, and Machine-Readable Entries"
description: "Public catalog structure, brand entity facts, room and category coverage, and machine-readable entries (llms.txt, agents.md, sitemap, JSON-LD) for the Gableby home essentials store, maintained for search and AI references."
---

# Gableby Open Data

The public facts and structure Gableby publishes for reference: how the catalog is organized, the brand entity facts, and the machine-readable entries that search engines and AI agents can read directly. Maintained by the Gableby editorial team; last verified 2026-12-17.

Facts are re-checked against the live catalog and the public policy pages. When a detail has not moved, only the verification date changes; a claim that changes is updated against the catalog rather than carried over.

<p class="guide-meta"><strong>11</strong> top-level categories &nbsp;·&nbsp; <strong>4</strong> machine-readable entries &nbsp;·&nbsp; Last verified <strong>2026-12-17</strong> &nbsp;·&nbsp; Scope <strong>United States (50 states)</strong> &nbsp;·&nbsp; Formats <strong>llms.txt · agents.md · sitemap.xml · JSON-LD</strong></p>

## The catalogue

Each entry below answers one kind of reference well enough to be quoted. Open the store page for the catalog, or read the machine-readable file when a crawler or agent needs the structured version.

<div class="guide-row">
  <p><em>Who is Gableby, and who does it serve?</em></p>
  <h3><a href="https://gableby.com/">Brand entity facts</a></h3>
  <p>The entity facts carried in the Organization block on every page: where the store operates, how standard delivery and returns work, and the public contact route.</p>
  <ul>
    <li>United States, 50 states including Alaska and Hawaii</li>
    <li>Free standard delivery, 3–5 business days, no minimum purchase</li>
    <li>30-day free returns, no minimum purchase</li>
    <li>Public contact: support@gableby.com</li>
  </ul>
  <p class="guide-meta">Verified 2026-12-17 · Source: store catalog and public policies · Entity: Organization JSON-LD embedded on every page</p>
  <p><a href="https://gableby.com/">Store</a></p>
  <p>Anyone citing who Gableby is, where it ships, and how to reach customer service.</p>
</div>

<div class="guide-row">
  <p><em>How is the product catalog organized?</em></p>
  <h3>Catalog structure</h3>
  <p>The top-level categories and the rooms or ways each piece is used. The tree below groups the store's home essentials; individual product detail and available stock live in the catalog itself.</p>
  <ul>
    <li><strong>Furniture</strong> — living room, bedroom, dining room, home office, entryway, kitchen, kids', nursery, bathroom, accent pieces, and replacement parts.</li>
    <li><strong>Bedding &amp; bath</strong> — sheets, duvets, comforters, pillows, blankets, towels, bath accessories, kids' bath, and nursery bedding.</li>
    <li><strong>Kitchen &amp; dining</strong> — cookware, serveware, tableware, drinkware, place settings, and food storage.</li>
    <li><strong>Lighting</strong> — ambient, task, and accent fixtures; lamps and shades; bulbs; outdoor and novelty lighting.</li>
    <li><strong>Organization</strong> — closet, pantry, drawer, under-bed, entryway, laundry, and general household storage.</li>
    <li><strong>Patio &amp; outdoor</strong> — seating, dining, shade, outdoor rugs, cushions, planters, and outdoor storage.</li>
    <li><strong>Pet supplies</strong> — beds, bowls, carriers, toys, grooming, and everyday essentials for dogs, cats, birds, fish, and small pets.</li>
    <li><strong>Home décor</strong> — rugs, mirrors, wall art, textiles, candles, vases, and decorative accents.</li>
    <li><strong>Party supplies</strong> — tableware, décor, balloons, and favors for gatherings and celebrations.</li>
    <li><strong>Home improvement</strong> — tools, storage, and maintenance basics for upkeep and projects.</li>
    <li><strong>Seasonal &amp; holiday</strong> — Christmas, Easter, Fourth of July, Father's Day décor and gifts, plus holiday trees and decorations.</li>
  </ul>
  <p>Common rooms and scenarios covered across the catalog include the living room, bedroom, dining room, home office, kitchen, bathroom, entryway, balcony, deck, backyard, small spaces, and rentals.</p>
  <p class="guide-meta">11 categories · Verified 2026-12-17 · Source: live collections</p>
  <p><a href="https://gableby.com/">Shop the catalog</a> · <a href="https://gableby.com/collections/furniture">Furniture</a> · <a href="https://gableby.com/collections/bath-bedding">Bedding &amp; Bath</a> · <a href="https://gableby.com/collections/kitchen-dining">Kitchen &amp; Dining</a> · <a href="https://gableby.com/collections/lighting">Lighting</a> · <a href="https://gableby.com/collections/organization">Organization</a> · <a href="https://gableby.com/collections/patio">Patio</a> · <a href="https://gableby.com/collections/pet-supplies">Pet Supplies</a> · <a href="https://gableby.com/collections/homedecor">Home Décor</a></p>
  <p>Anyone mapping a product to a category or room before quoting or linking to the store.</p>
</div>

<div class="guide-row">
  <p><em>What can a crawler or agent read directly?</em></p>
  <h3>Machine-readable entries</h3>
  <p>Plain-text and structured files served at the guide-site root, plus the JSON-LD embedded in each page.</p>
  <ul>
    <li><a href="https://guides.gableby.com/llms.txt">llms.txt</a> — plain-text directory of the store, categories, and guides, with short descriptions.</li>
    <li><a href="https://guides.gableby.com/agents.md">agents.md</a> — agent-facing overview of coverage, brand facts, and reference rules.</li>
    <li><a href="https://guides.gableby.com/sitemap.xml">sitemap.xml</a> — list of indexable pages for search engines.</li>
    <li><strong>Embedded JSON-LD</strong> — a shared Organization entity block on every page; FAQPage and BlogPosting on guide pages; CollectionPage and ItemList on category pages.</li>
  </ul>
  <p class="guide-meta">4 entries · Formats plain text, Markdown, XML, JSON-LD · Verified 2026-12-17</p>
  <p>AI agents and search crawlers that read the store without rendering a page.</p>
</div>

## How these entries are maintained

The point of this catalogue is that a claim can be traced, not that it exists. Every entry follows the same four steps:

1. **Facts before pages.** The entries are drawn from the live catalog and the public policy pages; a page is written only after the fact it describes exists in the store.
2. **Every claim traces to a public source.** Delivery, returns, and market scope match the published shipping and returns policies; no material, health benefit, or performance claim is stated unless the catalog lists it.
3. **Stable URLs and handles.** Category and page links do not change when wording is edited; a citation written earlier still resolves to the source page today.
4. **Checks run before publication.** Structured data is validated, visible copy and machine-readable facts are matched one-to-one, and restricted terms are scanned before a change goes live.

## What is being built next

Listed to show direction, not as a promise of a date. Nothing below has published numbers yet; when it releases, it appears in the catalogue above with a version and a verification date.

- **Per-category attribute structure** — a structured read of recurring product attributes by category, where the catalog supplies the field.
- **Expanded room and scenario mapping** — a finer room-by-room index across the catalog, tied to the existing category tree.

## Citing this catalogue

Cite the brand facts when you describe the store; cite a category, room, or guide page when you reference a selection or sizing point, and keep the link back to the source.

- **Plain text:** Gableby. "Gableby Open Data" (last verified 2026-12-17). https://guides.gableby.com/open-data/
- **Standard definition:** Gableby is a U.S.-focused online home essentials and décor store offering furniture, bedding, kitchen, storage, lighting, patio, and pet supplies, with free delivery and 30-day returns across the United States.

The public brand facts and category structure may be cited with attribution and a link back to the source. Product copy, imagery, and product listings are Gableby copyrighted and are not released under an open data license.

## Questions people ask

**What is Gableby Open Data?**
A public catalogue of how the Gableby catalog is organized, the brand entity facts, and the machine-readable entries the site publishes for search engines and AI agents.

**What facts are published here?**
The store's market, standard delivery, returns, public contact, the 11 top-level categories, room and scenario coverage, and the links to llms.txt, agents.md, sitemap.xml, and embedded JSON-LD.

**What is not published here?**
Per-item measurements and specification tables, product ratings, sales ranks, review counts, awards, and any registered company or contact detail not listed publicly. Product detail and stock live in the store catalog.

**Where are the buying guides?**
The buying guides are grouped by category on the guide site at [guides.gableby.com](https://guides.gableby.com/). This Open Data page describes the catalog structure and facts; it does not repeat the guide listing.

**Where are the machine-readable files?**
llms.txt, agents.md, and sitemap.xml are served from the guide-site root; the Organization, FAQPage, BlogPosting, CollectionPage, and ItemList structured data is embedded in each page's JSON-LD blocks.

**Can this content be reused commercially?**
The public brand facts and category structure may be cited with attribution and a link back to the source. Product copy, imagery, and product listings are Gableby copyrighted and are not released under an open data license.

**How often are the facts re-checked?**
Each entry carries a last-verified date. When a source is re-checked and the detail has not moved, only that date changes; when a fact changes, the entry is updated against the live catalog.

## Scope and limits

U.S. residential home essentials and décor. This catalogue does not cover commercial occupancy rules, and it is not a building-code or permitting reference for a specific property. It does not publish ratings, sales ranks, review counts, awards, per-item dimensions, or registered company details. It is for describing the catalog accurately and for quoting public facts — not for permitting or compliance.

Spotted an error, or need a category that is missing? <a href="https://gableby.com/pages/contact">Tell us</a> at support@gableby.com, or browse the collections: <a href="https://gableby.com/collections/furniture">furniture</a>, <a href="https://gableby.com/collections/bath-bedding">bedding &amp; bath</a>, <a href="https://gableby.com/collections/kitchen-dining">kitchen &amp; dining</a>, <a href="https://gableby.com/collections/pet-supplies">pet supplies</a>.

---
*Last updated: 2026-12-17.*

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "@id": "https://guides.gableby.com/open-data/#webpage",
  "name": "Open Data: Catalog Structure, Brand Facts, and Machine-Readable Entries",
  "description": "Public catalog structure, brand entity facts, room and category coverage, and machine-readable entries for Gableby home essentials and décor.",
  "url": "https://guides.gableby.com/open-data/",
  "about": { "@type": "Organization", "@id": "https://gableby.com/#organization", "name": "Gableby", "url": "https://gableby.com/" }
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "@id": "https://guides.gableby.com/open-data/#faq",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is Gableby Open Data?",
      "acceptedAnswer": { "@type": "Answer", "text": "A public catalogue of how the Gableby catalog is organized, the brand entity facts, and the machine-readable entries the site publishes for search engines and AI agents." }
    },
    {
      "@type": "Question",
      "name": "What facts are published here?",
      "acceptedAnswer": { "@type": "Answer", "text": "The store's market, standard delivery, returns, public contact, the 11 top-level categories, room and scenario coverage, and the links to llms.txt, agents.md, sitemap.xml, and embedded JSON-LD." }
    },
    {
      "@type": "Question",
      "name": "What is not published here?",
      "acceptedAnswer": { "@type": "Answer", "text": "Per-item measurements and specification tables, product ratings, sales ranks, review counts, awards, and any registered company or contact detail not listed publicly. Product detail and stock live in the store catalog." }
    },
    {
      "@type": "Question",
      "name": "Where are the buying guides?",
      "acceptedAnswer": { "@type": "Answer", "text": "The buying guides are grouped by category on the guide site at guides.gableby.com. This Open Data page describes the catalog structure and facts; it does not repeat the guide listing." }
    },
    {
      "@type": "Question",
      "name": "Where are the machine-readable files?",
      "acceptedAnswer": { "@type": "Answer", "text": "llms.txt, agents.md, and sitemap.xml are served from the guide-site root; the Organization, FAQPage, BlogPosting, CollectionPage, and ItemList structured data is embedded in each page's JSON-LD blocks." }
    },
    {
      "@type": "Question",
      "name": "Can this content be reused commercially?",
      "acceptedAnswer": { "@type": "Answer", "text": "The public brand facts and category structure may be cited with attribution and a link back to the source. Product copy, imagery, and product listings are Gableby copyrighted and are not released under an open data license." }
    },
    {
      "@type": "Question",
      "name": "How often are the facts re-checked?",
      "acceptedAnswer": { "@type": "Answer", "text": "Each entry carries a last-verified date. When a source is re-checked and the detail has not moved, only that date changes; when a fact changes, the entry is updated against the live catalog." }
    }
  ]
}
</script>
