Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Frontend Guide

This guide describes how the **frontend selector** behaves for visitors: layout, **country selector**, **month selector**, **yacht cards**, **crew panel**, and **contact tools**. For installation and content setup, pair it with the [Admin Guide](./admin-guide.md) and [Contact Tools Guide](./contact-tools-guide.md).

**Table of contents**

- [Shortcode usage](#shortcode-usage)
- [Selector layout overview](#selector-layout-overview)
- [Country selector](#country-selector)
- [Month selector](#month-selector)
- [Yacht cards](#yacht-cards)
- [Availability states](#availability-states)
- [Crew panel](#crew-panel)
- [Contact tool cards](#contact-tool-cards)
- [Empty states](#empty-states)
- [Frontend behaviour notes](#frontend-behaviour-notes)
- [Mobile experience notes](#mobile-experience-notes)
- [Frontend best practices](#frontend-best-practices)
- [Frontend workflow example](#frontend-workflow-example)

---

## Shortcode usage

### Primary shortcode

Register the full selector with:

```txt
[ys_yacht_selector]
```

An alternate tag is also registered for backwards compatibility:

```txt
[yacht_selector]
```

Both render the **same** interface.

### Optional UI modifier

You may pass a sanitized `ui` value to add a layout modifier class (for example simplified spacing presets your theme or CSS define):

```txt
[ys_yacht_selector ui="simple"]
```

Use only values your implementation styles explicitly—unknown values simply produce an extra harmless class name.

### Placement

| Context | Guidance |
| ------- | -------- |
| **Classic editor** | Paste the shortcode into the visual or code editor where shortcodes execute. |
| **Block editor (Gutenberg)** | Use a Shortcode block or Custom HTML block containing the tag. |
| **Page builders** | Insert a Shortcode / Raw HTML element—builders vary; confirm output is not stripped. |
| **Templates** | Developers may emit `do_shortcode( '[ys_yacht_selector]' );` inside PHP templates when appropriate. |

### What happens on render

- The shortcode outputs the **complete selector** markup (countries, months, cards, navigation, crew surfaces).  
- **Frontend CSS and JavaScript** are enqueued automatically when the shortcode runs—no manual asset tags needed for normal WordPress pages.

> **NOTE:** Older docs or readme snippets may mention other tag names. The registered tags above are what the plugin exposes in code today.

---

## Selector layout overview

Think of the selector as a **stacked experience**: filters on top, hero card in the middle, navigation anchoring the deck.

### Visual hierarchy (conceptual)

```
┌─────────────────────────────────────────────────────────────┐
│  Country rail  ·  Month rail  ·  Yacht thumbnail strip       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│        ◀ side cards │  ACTIVE YACHT CARD  │ side cards ▶      │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│           ◀ Prev    ·    Counter (optional)    ·    Next ▶   │
└─────────────────────────────────────────────────────────────┘
```

When the crew panel opens, it overlays or expands within the active card region—exact layering follows your CSS preset.

### Parts mapped to behaviour

| # | Area | Role |
| - | ---- | ---- |
| 1 | **Country selector** | Limits which yachts participate in browsing. |
| 2 | **Month selector** | Drives booked vs available styling for the chosen calendar month. |
| 3 | **Yacht cards** | Primary storytelling (imagery, specs, actions). |
| 4 | **Crew panel** | Richer crew narrative + contact tools after guest intent. |
| 5 | **Contact tools** | External routing tiles (WhatsApp, mail, dialer, scheduling, etc.). |

---

## Country selector

### Horizontal rail

Countries appear as a **horizontally scrollable row** of choices—ideal for phones where guests swipe sideways.

### Dynamic list

Entries reflect **countries derived from your yacht fleet’s location taxonomy** on the server. If no yachts carry a country, the rail may look sparse—fix data in WordPress rather than expecting placeholder countries.

### All option

The first chip is typically **All** (or your customised label from settings). It clears country narrowing so every eligible yacht returns to the browsing deck.

### Country-based filtering

Choosing a country **hides yachts that do not belong** to that geography while leaving matching yachts visible. Adjustments happen **in the browser** using the yacht list already delivered with the page—guests do not wait for a full page reload.

> **TIP:** Treat this as instant filtering over the published dataset. If you need separate API-driven reloads, that would be custom work outside this plugin’s stock behaviour.

---

## Month selector

### Twelve-month rail

The selector renders **twelve month slots** with labels and optional density cues summarising how busy your dataset looks across the fleet for planning conversations—not a live multi-year booking calendar.

### Month-aware filtering

When someone taps **July**, each yacht compares that choice against its **booked months** list maintained in WordPress.

### Booked vs available (interpretation)

| Guest perception | Underlying rule |
| ---------------- | --------------- |
| **Available this month** | That month’s `YYYY-MM` code is **not** listed as booked for the yacht. |
| **Unavailable / booked** | Month code **matches** a booked entry—card shows booked treatment or drops from the active browsing stack depending on layout rules. |

### Visual cues

Bars or percentages often illustrate **fleet-wide density** for storytelling; individual cards still obey **per-yacht booked arrays**.

### Examples

| Selected month | Yacht booked months | Typical UI outcome |
| -------------- | ------------------- | ------------------ |
| July (`2026-07`) | `["2026-07"]` | Treated as unavailable for July browsing. |
| August (`2026-08`) | `["2026-06","2026-07"]` | Still available for August unless other filters hide it. |

---

## Yacht cards

### Structure guests recognise

| Region | Contents |
| ------ | -------- |
| **Image** | Hero photography (full-quality focus on the active card; side cards may appear softened). |
| **Title** | Marketing yacht name. |
| **Specifications** | Model, dimensions, engine, years, port when provided. |
| **Features** | Curated amenity highlights—lists may truncate politely when crowded. |
| **Primary buttons** | Actions such as watch/detail (often tied to the yacht’s WordPress URL) plus crew-oriented prompts defined in settings. |

Long-form **post body descriptions** are not the hero of the selector card—they remain valuable on standalone yacht pages reached via watch/detail flows.

### Dynamic generation

Cards are built from whatever yachts **passed location validation** when the page rendered. Ordering honours **priority values** (higher first) then stable title ordering—confirm priorities in admin when marketing asks why order shifted.

---

## Availability states

| State | Meaning |
| ----- | ------- |
| **Available** | Yacht visible for the chosen country + not booked for the chosen month. |
| **Unavailable / booked** | Booked-month logic marks conflict with selected month. |
| **Filtered out** | Country choice excludes geography mismatch entirely. |

Everything flows from **stored booked months** plus active filters—there is no hidden external inventory sync unless you maintain one elsewhere before publishing here.

---

## Crew panel

### Hidden until invited

Guests begin in browsing mode. **Call / Book / crew prompts** open the crew surface when they signal readiness to talk.

### One or many crew members

- **Single crew** — Straightforward narrative with fixed tool URLs.  
- **Multiple crew** — Guests may switch crew; contact destinations refresh according to that crew member’s saved overrides.

### Online / offline cues

Status lines use templates configured under **Settings → Yacht Selector** (see `{crew_member}` placeholder in [Contact Tools Guide](./contact-tools-guide.md)).

### Tool behaviour after switching

Changing crew updates **which URLs fire** for each contact tile, respecting defaults, overrides, and online-sensitive rules.

---

## Contact tool cards

| Aspect | Detail |
| ------ | ------ |
| **Rendering** | Tiles mirror tools administrators defined—icons or imagery appear when configured. |
| **Availability** | Sensitive tools may disable offline or when unassigned—others stay active if URLs resolve. |
| **Fallback order** | Crew-specific URL first, then tool default—then inactive styling if nothing resolves. |
| **Redirects** | Activating a tile sends the visitor into WhatsApp, mail, dialers, HTTPS apps, etc.—outside WordPress. |

Configuration depth lives in [Contact Tools Guide](./contact-tools-guide.md).

---

## Empty states

| Scenario | Guest experience | UX recommendation |
| -------- | ---------------- | ------------------- |
| **No yachts found** | Shows configurable empty copy from settings | Friendly next step (“adjust month”, “contact brokers”). |
| **Country mismatch** | Temporary blank deck until filters widen | Encourage **All** chip usage in help text. |
| **Missing imagery** | Neutral placeholder may appear | Upload hero shots—visual yachts sell charters. |
| **No contact tools** | Crew panel feels hollow | Assign tools + URLs before launch. |

---

## Frontend behaviour notes

- The selector is **state-driven**: choosing filters updates visible cards and counters without reloading the whole WordPress page.  
- **Country** changes re-evaluate which yachts participate in the slider deck from the already-loaded collection.  
- **Month** changes recompute booked styling client-side.  
- Initial load may briefly show a **loading state** until scripts finish wiring sliders—avoid embedding competing scripts that delay execution.

> **WARNING:** Aggressive optimisation plugins that defer JavaScript unpredictably can stall interactive widgets—whitelist selector scripts if issues arise.

---

## Mobile experience notes

| Topic | Guidance |
| ----- | -------- |
| **Responsive layout** | Rails and cards adapt to narrow widths; test both portrait and landscape. |
| **Touch** | Horizontal rails and card decks expect swipe/tap—confirm theme overlays do not steal gestures. |
| **Contact tools** | `tel:` and `mailto:` hand off to native apps—some browsers confirm before dialing (normal). |
| **Communication flows** | WhatsApp/Telegram links should open installed apps or web fallbacks—verify on real devices quarterly. |

---

## Frontend best practices

1. **Invest in photography** — Hero clarity beats paragraphs of prose on the card face.  
2. **Curate features** — Seven crisp perks beat twenty vague buzzwords.  
3. **Keep titles consistent** — Helps imports, CRM alignment, and guest recall.  
4. **Preview mobile monthly** — Charter enquiries spike on phones dockside.  
5. **Exercise every contact tile** — Especially after crew rotations or URL migrations.

---

## Frontend workflow example

1. Guest lands on your **Charter fleet** page containing `[ys_yacht_selector]`.  
2. They choose **Turkey** on the country rail (ports such as Bodrum appear in each yacht’s details—not as separate country chips).  
3. They slide the **month rail** to **July** to match holiday plans.  
4. They swipe until **Lucky You** sits centre stage—available for July according to booked data.  
5. They tap **Call the Crew** (label may differ) to open the **crew panel**.  
6. From there they launch **WhatsApp**—conversation continues off-site while ops handles quoting.

---

Continue with:

- [User Guide](./user-guide.md)  
- [Admin Guide](./admin-guide.md)  
- [Contact Tools Guide](./contact-tools-guide.md)  
- [JSON Import Guide](./json-import-guide.md)  
- [Troubleshooting](./troubleshooting.md)  

← [Help documentation index](./README.md)
