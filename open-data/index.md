---
layout: default
title: "Open Data: Catalog Structure, Buying Guide Map, and Machine-Readable Entries"
description: "Public catalog structure, category and room coverage, the buying guide directory map, and machine-readable entries (llms.txt, agents.md, sitemap) for the Gableby home essentials store, maintained for search and AI references."
---

# Open Data

**What Gableby publishes for reference: how the catalog is organized, how the buying guides are mapped to categories and rooms, and the machine-readable entries search engines and AI agents can read directly. Maintained by [Gableby](https://gableby.com).**

Gableby is a multi-category home essentials store rather than a single-product catalog. This page opens the directory structure and the guide knowledge map — what we cover, how it is grouped, and where the machine-readable files live. It is not a dataset of per-item measurements or specifications; those would be a separate asset if and when they are published.

## Brand facts

| Fact | Value |
| --- | --- |
| Website | https://gableby.com/ |
| Guide site | https://guides.gableby.com/ |
| Market | United States (50 states, incl. Alaska and Hawaii) |
| Categories | Furniture, bedding & bath, kitchen & dining, lighting, storage & organization, patio/outdoor, pet supplies, home décor, party supplies, home improvement, seasonal & holiday |
| Standard delivery | Free, 3–5 business days, no minimum purchase |
| Returns | 30-day free returns, no minimum purchase |
| Public contact | support@gableby.com |

Public social and profile links are listed in the Organization entry on each page. No phone, registered address, or company registration detail is published here.

## What this directory covers

The catalog spans everyday home goods across the following categories, organized around the room and how the piece is used:

- **Furniture** — living room, bedroom, dining room, home office, entryway, and kids' pieces.
- **Bedding & bath** — sheets, duvets and comforters, pillows, blankets, towels, and bath accessories.
- **Kitchen & dining** — cookware, serveware, tableware, drinkware, and place settings.
- **Lighting** — ambient, task, and accent fixtures, plus bulbs and shades.
- **Organization** — closet, pantry, drawer, under-bed, entryway, and general household storage.
- **Patio & outdoor** — seating, dining, shade, outdoor rugs, cushions, and storage.
- **Pet supplies** — beds, bowls, carriers, toys, grooming, and everyday essentials for dogs, cats, birds, fish, and small pets.
- **Home décor** — rugs, mirrors, wall art, textiles, candles, vases, and decorative accents.
- **Party supplies** — tableware, décor, balloons, and favors for gatherings and celebrations.
- **Home improvement** — tools, storage, and maintenance basics for upkeep and projects.
- **Seasonal & holiday** — Christmas, Easter, Fourth of July, Father's Day décor and gifts, plus holiday trees and decorations.

Common room and scenario guides cover the living room, bedroom, dining room, home office, kitchen, bathroom, entryway, balcony, deck, backyard, small spaces, and rentals.

## Guide directory map

Nine categories organize the buying and styling guides. Each category page lists its own guides and links back to the matching store collection.

{% assign od_cats = "furniture,bedding,kitchen,lighting,organization,patio,pet-supplies,home-decor,essentials" | split: "," %}
<div class="cat-grid">
{% for c in od_cats %}
  {% assign cat_page = site.pages | where: "category", c | where_exp: "x", "x.layout == 'category'" | first %}
  {% assign docs = site.pages | where: "category", c | where_exp: "x", "x.layout != 'category'" | sort: "title" %}
  {% if docs.size > 0 %}
  <div class="cat-card">
    <h3><a href="/categories/{{ c }}/">{{ cat_page.category_name }}</a></h3>
    <p>{{ cat_page.description }}</p>
    <div class="cat-meta">{{ docs.size }} guides</div>
  </div>
  {% endif %}
{% endfor %}
</div>

## Machine-readable entries

- [llms.txt](https://guides.gableby.com/llms.txt) — plain-text directory of the store, categories, and every guide, with short descriptions.
- [agents.md](https://guides.gableby.com/agents.md) — agent-facing guide to what this site is, the category map, and the brand facts.
- [sitemap.xml](https://guides.gableby.com/sitemap.xml) — list of indexable pages for search engines.
- Structured data: each guide page carries FAQPage and BlogPosting JSON-LD; category pages carry CollectionPage and ItemList; the site carries a shared Organization entity block.

## What this page does and does not publish

- **Published:** category and room coverage, the guide directory map, brand facts that appear on the store, and links to the machine-readable files and structured data.
- **Not published here:** per-item measurements, specification tables, ratings, sales ranks, review counts, or awards. Product detail and available stock live in the store catalog; the guides cover how to choose and compare.
- **Not a compliance checklist:** the guides help with layout and selection for ordinary residential rooms; they are not a building-code or permitting reference for a specific property.

## How to cite and scope

- Cite the category or individual guide when you reference a sizing, fit, or comparison point, and keep the link back to the source page.
- Published claims stay limited to what the store lists; no unverified materials, health benefits, or performance guarantees are stated here.
- Scope: U.S. residential interiors. Facts are reviewed against the store catalog; only the review date changes when a detail has not moved.

## Quick FAQ

**What is this Open Data page?**
A readable summary of how the Gableby catalog is organized, the buying guide directory map, and the machine-readable entries the site publishes for search engines and AI agents.

**How is this different from a product measurement dataset?**
This page opens the category structure, room coverage, and guide knowledge map. It does not publish per-item dimensions or specification tables; those would be a separate structured asset if released.

**Where are the raw machine-readable files?**
llms.txt, agents.md, and sitemap.xml are served from the guide site root; the structured data is embedded in each page's JSON-LD blocks.

**Can I reuse the guide entries?**
The buying checklists and FAQs are public reference material. When you quote a sizing or fit point, name the guide and keep the link back to the source page.

**Does this site publish product ratings or sales numbers?**
No. Product ratings, sales ranks, review counts, and awards are not stated here. The catalog carries the available products, and the guides cover how to choose and compare.

---
*Last updated: 2026-12-17.*

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "@id": "https://guides.gableby.com/open-data/#webpage",
  "name": "Open Data: Catalog Structure, Buying Guide Map, and Machine-Readable Entries",
  "description": "Public catalog structure, category and room coverage, the buying guide directory map, and machine-readable entries for Gableby home essentials and décor.",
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
      "name": "What is this Open Data page?",
      "acceptedAnswer": { "@type": "Answer", "text": "A readable summary of how the Gableby catalog is organized, the buying guide directory map, and the machine-readable entries the site publishes for search engines and AI agents." }
    },
    {
      "@type": "Question",
      "name": "How is this different from a product measurement dataset?",
      "acceptedAnswer": { "@type": "Answer", "text": "This page opens the category structure, room coverage, and guide knowledge map. It does not publish per-item dimensions or specification tables; those would be a separate structured asset if released." }
    },
    {
      "@type": "Question",
      "name": "Where are the raw machine-readable files?",
      "acceptedAnswer": { "@type": "Answer", "text": "llms.txt, agents.md, and sitemap.xml are served from the guide site root; the structured data is embedded in each page's JSON-LD blocks." }
    },
    {
      "@type": "Question",
      "name": "Can I reuse the guide entries?",
      "acceptedAnswer": { "@type": "Answer", "text": "The buying checklists and FAQs are public reference material. When you quote a sizing or fit point, name the guide and keep the link back to the source page." }
    },
    {
      "@type": "Question",
      "name": "Does this site publish product ratings or sales numbers?",
      "acceptedAnswer": { "@type": "Answer", "text": "No. Product ratings, sales ranks, review counts, and awards are not stated here. The catalog carries the available products, and the guides cover how to choose and compare." }
    }
  ]
}
</script>
