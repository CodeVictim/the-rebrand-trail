# Brief: a game that makes design systems "click"

## The goal
People keep not understanding design systems, no matter how many times they're explained. They're abstract: you can't *see* how a change cascades. I want a game (or game-like visual) that makes it obvious:

- **Atomic Design** (Brad Frost): tokens → atoms → molecules → organisms → templates/pages. A change at one level flows down to everything built on it.
- **OOUX** (Sophia Prater, ORCA: Objects, Relationships, CTAs, Attributes): define the objects people care about first. Screens follow from the objects, so one object definition shows up consistently everywhere.
- **Drift:** what happens when changes are made as one-offs instead of through the system. They look fine today, but future changes (a rebrand, a theme, an accessibility fix) don't reach them.

## Audience and tone
Stakeholders, devs, PMs, **and marketing**. Don't alienate marketing:
- The design system starts from their branding. It is NOT the brand, but it respects the brand and lives close to it.
- Marketing requests are real business needs (campaigns, seasonal looks, promos). Don't treat marketing as the villain. The question is *how* the system says yes, not whether it should.
- Real-world references: Brad Frost's themeable systems (core + brand + campaign theme layers, e.g. a Valentine's campaign theme); Adobe Consonant (marketing system built on Spectrum); GitHub Primer Product UI + Primer Brand for marketing.

## Ideas that must be in it
- Choices with real alternatives, each leading to a slightly different result.
- After a choice, show **where** the change lands in the system and how far it cascades, or show that it's a one-off that introduces drift.
- Seeing the other paths ("if I'd chosen this instead") is valuable.
- **Holidays / seasonal themes:** different styles are allowed, but if the system is set up right, everything stays consistent when the theme switches. If it isn't, things look way off (e.g. winter decorations still up in October, half the product themed).
- A rebrand as a payoff moment, where earlier one-offs get exposed.
- A reset / start over option.

## What's been tried (index.html in this folder)
1. **Three explainer levels** ("Cascade": a rebrand challenge, a token playground, an OOUX object map). Too much like a demo, not a game. Rejected.
2. **Choose-your-own-adventure with a live system map** ("Drift"). The idea was right, but it felt too "modern"/generic.
3. **Current: "Build It Right."** Retro, Oregon Trail-style. A pixel building stands on BRAND ground with a TOKENS foundation. Each chapter (holiday promo, cramped cards, a new "Saved search" object, an accessibility audit, a rogue dropdown, seasonal themes, a rebrand) offers 3 choices. System choices build into the structure; one-offs get bolted on in mismatched materials and keep their old colors after the rebrand. There's a season switcher, field notes with sources, and a final inspection (certificate of occupancy vs. CONDEMNED).

**Status:** fun, but it isn't fully clicking yet. I'm open to a different concept entirely, not just polish.

## What I'd like from you
1. Play index.html first.
2. Pitch **2–3 different concepts** (mechanic, metaphor, why it would click) before building. Don't just restyle the current one. Possible directions: a game where you actually make the changes yourself instead of picking from a menu; a puzzle; a sim; something tactile like snapping pieces together.
3. Then build the one I pick as a single self-contained HTML file (no build step), playable in a browser.

## Constraints
- Token naming should be semantic, by role/function (e.g. `color.action.primary`), not by raw value or code names.
- Keep text short and plain. No jargon walls.
- Works on a laptop screen; leave comfortable padding at the edges.
- Sample data only. Nothing company-specific.
