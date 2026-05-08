Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Yacht Selector Admin Guide

This guide is for **WordPress administrators**, **charter operators**, and **content managers** who configure Yacht Selector, maintain yachts and crew, and keep the public selector accurate.

If you need visitor-facing explanations instead, start with the [User Guide](./user-guide.md).

**Table of contents**

- [Admin Overview](#admin-overview)
- [Plugin Settings](#plugin-settings)
- [Selecting the Yacht Post Type](#selecting-the-yacht-post-type)
- [Managing Yacht Content](#managing-yacht-content)
- [Managing Yacht Images](#managing-yacht-images)
- [Managing Locations](#managing-locations)
- [Managing Availability](#managing-availability)
- [Managing Extra Features](#managing-extra-features)
- [Managing Crew Members](#managing-crew-members)
- [Assigning Crew to Yachts](#assigning-crew-to-yachts)
- [Managing Frontend Text Labels](#managing-frontend-text-labels)
- [Admin Workflow Example](#admin-workflow-example)
- [Admin Checklist](#admin-checklist)
- [Common Mistakes](#common-mistakes)

---

## Admin Overview

### Plugin role inside WordPress

Yacht Selector installs like any WordPress plugin. It registers:

- The **settings screen** under **Settings → Yacht Selector** (you may also use **Settings** from the Plugins list).  
- **Structured fields** on your chosen yacht **post type** (dimensions, availability, crew links, and more).  
- A **location taxonomy** tailored to countries and ports.  
- **Crew** records used when assigning people to yachts.  
- **Contact tools** your administrators define so URLs stay manageable—not scattered across dozens of posts.  

### Relationship between yachts, crew, tools, and frontend selector

| Piece | Role |
| ----- | ---- |
| **Yacht posts** | Hold factual yacht content plus availability and assignments—the selector reads from here. |
| **Locations** | Control country/port tagging so filtering behaves predictably. |
| **Crew records** | Store names, schedules, and per-tool URLs when your workflow uses them. |
| **Contact tools** | Define the communication channels (phone, messaging, scheduling, etc.) available on cards. |
| **Settings** | Global labels, lists, post-type choice, and JSON import—all influence what visitors read and see. |
| **Shortcode page** | The page where you embed the selector becomes the browsing experience guests use. |

### Content-driven architecture

What visitors experience is **driven by the content you maintain**. There is no separate “fake dataset” to edit unless you rely on JSON import as your bulk workflow. Keeping posts, taxonomy terms, crew links, and text settings tidy is how you keep the selector premium.

---

## Plugin Settings

Open **Settings → Yacht Selector**. The screen is organised into tabs you will see in the admin UI:

| Tab / area | What it controls |
| ---------- | ---------------- |
| **General** | Whether to use the plugin’s built-in yacht post type or attach to another public post type, plus the **location taxonomy slug** your site should use. |
| **Lists** | **Model** options and **Extra feature** options—repeatable lists that standardise dropdowns across yacht posts. |
| **Frontend Texts** | Button labels, book labels, empty-state copy, crew section headings, online/offline status lines, optional status icon. |
| **JSON Import** | Paste or upload structured yacht JSON for bulk validation and import (see [JSON Import Guide](./json-import-guide.md)). |

### Selected yacht post type

Choosing **Use an existing post type** lets Yacht Selector attach its meta boxes and taxonomy behaviour to another CPT—ideal when yachts already live elsewhere.

### Frontend texts and labels

These strings replace hard-coded wording across the selector:

| Typical setting | Example use |
| ---------------- | ----------- |
| Watch-related button | Often opens the yacht’s normal WordPress URL (your “watch” or detail flow). |
| Book / crew buttons | Open the crew panel or primary actions—wording is yours. |
| Call button | Same idea—labels should match how you speak to guests. |
| Booked label | Shown when a yacht is marked unavailable for the selected month. |
| All label | Country rail entry that clears country filtering. |
| Empty state | Displayed when filters leave no yachts to show. |
| Crew titles / subtitles | Frame the crew story on the card. |

### Empty states

When nothing matches filters, guests see your **empty state** message from settings—keep it helpful (“Try another month or contact us”) rather than abrupt.

### Model options

Each line becomes a selectable **model** value on yacht posts (for example *Gulet*, *Motor Yacht*). Keeping this list curated avoids typos that break reporting later.

### Extra feature options

Same pattern for amenities—entries here define what editors can tick or assign consistently on each yacht.

### JSON import area

Administrators paste JSON or upload a `.json` file according to the plugin’s validation rules. Imports can create terms and posts—plan carefully on production sites.

### Global scope

> **NOTE:** Settings apply **site-wide**. Changing the **All** label or empty-state text updates **every** page that embeds the selector shortcode.

### Frontend rendering

Changes to lists and labels appear on the public selector after save—subject to caching plugins or CDN layers that might delay updates briefly.

---

## Selecting the Yacht Post Type

### How it works

Yacht Selector always reads yachts from **one active WordPress post type**:

- The plugin’s own **yacht** post type (provided out of the box), **or**  
- Another **public** post type you designate in settings—when “Use an existing post type” is enabled.

The plugin **does not invent yacht posts**; it surfaces whichever CPT you pointed it at.

### Changing the data source

Switching the selected CPT later means:

- Meta boxes and panels attach to the **new** post type’s edit screens.  
- Only posts of that type appear in the selector **once locations are valid** for those posts.  

### Practical recommendations

| Recommendation | Why |
| -------------- | --- |
| Pick once, commit | Moving fleets between CPTs mid-season causes editorial churn. |
| Align editors | Everyone should publish yachts under the same structure you configured. |
| Confirm visibility | Only **published** yachts with valid location data appear publicly—draft posts stay hidden. |

### Consistency recommendations

- Match the CPT to wherever SEO landing pages already live when possible.  
- Avoid pointing accidentally at unrelated CPTs (blog posts, testimonials)—guests would see wrong cards.

---

## Managing Yacht Content

Use your yacht post editor plus the Yacht Selector meta panel (tabs such as **Location**, **Specifications**, **Features**, **Crew**, **Media**).

### Field guide

| Field | Purpose | Guest impact |
| ----- | ------- | ------------- |
| **Title** | Yacht marketing name | Headline on cards and thumbnails. |
| **Description / body** | Long-form story | Used where your theme or workflow surfaces post content (detail views, SEO). |
| **Featured image** | Primary hero photography | Card imagery when no override is set (see Managing Yacht Images). |
| **Yacht card image override** | Dedicated attachment | Overrides featured image on selector cards when provided. |
| **Model** | Dropdown from settings list | Specification row + clarity for brokers. |
| **Length / beam** | Decimal-friendly dimensions | Specification grid—supports values such as `28.5`. |
| **Engine** | Text summary | Appears with specifications. |
| **Build year / refit year** | Numeric | Age story for premium positioning. |
| **Cabins / guests / crew counts** | Integers | Capacity storytelling at a glance. |
| **Priority** | Numeric ordering hint | Higher numbers surface earlier when multiple yachts compete for attention. |
| **Extra features** | Checkbox-style selections | Highlights amenities with consistent naming. |

### Availability

Managed separately under booked months (see **Managing Availability**)—month selections on the frontend compare against those values.

### Why clean content matters

Duplicate titles confuse imports and crew conversations. Sparse specs undermine trust. Precise dimensions and honest availability prevent angry guests later—even though Yacht Selector is **not** a booking engine.

---

## Managing Yacht Images

### Priority behaviour

When the selector loads imagery for a yacht card, it resolves sources in this order:

| Priority | Source |
| -------- | ------ |
| **1** | **Card image override** — attachment chosen in the yacht meta panel when present and valid. |
| **2** | **Featured image** — WordPress featured image for that yacht post. |
| **3** | **Fallback** — neutral placeholder when neither attachment exists. |

Side-card previews may use smaller derivatives automatically for performance; the centre card receives the best available attachment-backed quality.

### Quality recommendations

- Shoot **landscape** hero imagery with consistent lighting so decks feel cohesive in the slider.  
- Aim for **sharp originals** (within hosting limits); oversized multi-megabyte files slow mobile browsing.

### Aspect ratio consistency

Pick one dominant framing—mast-forward wide shots or stern-quarter angles—and stick to it fleet-wide so cards align visually.

### Optimisation recommendations

- Compress responsibly before upload (TinyPNG, ShortPixel, etc.).  
- Prefer WordPress-generated sizes rather than forcing giant originals inline everywhere.

> **TIP:** Override sparingly: only vessels needing bespoke crops should use the dedicated card image field.

---

## Managing Locations

### Hierarchy

The plugin expects a **parent / child** pattern inside its configured location taxonomy:

| Level | Meaning |
| ----- | ------- |
| **Country** | Parent term (for example *Turkey*, *Croatia*). |
| **Port** | Optional child term under that country (for example *Bodrum*, *Split*). |

Guests usually filter by **country** on the selector rail; ports provide finer storytelling inside yacht records.

### Country filtering behaviour

Only yachts tagged with terms under this taxonomy appear once filtering narrows. Yachts missing appropriate assignments disappear from the browsing deck—not because they unpublished, but because they lack location linkage.

### Unknown fallback behaviour

Bulk imports or incomplete entries sometimes yield placeholder geography until editors tidy data. Treat unknown placeholders as a signal to review taxonomy assignments promptly—guest experience suffers when everything collapses into vague geography.

### Best practices

| Practice | Detail |
| -------- | ------ |
| **Clean slugs** | Avoid accented URLs unless your workflow demands them—duplicate detection stays cleaner with ASCII slugs. |
| **Consistent naming** | “Turkey” vs “Türkiye” duplicates confuse editors—pick one convention. |
| **Avoid duplicate ports** | Multiple child terms with identical intent fragment assignments (“Bodrum Marina” vs “Bodrum Port”). Merge thoughtfully. |
| **Flag imagery** | Country-level flags (when configured) polish the rail—maintain square PNG/SVG assets for clarity. |

---

## Managing Availability

### Booked month model

Each yacht carries a list of **booked** calendar months—months where that yacht should behave as unavailable for browsing relative to the visitor’s selected month.

### Format

Store months as **`YYYY-MM`** strings:

| Example | Meaning |
| ------- | ------- |
| `2026-06` | June 2026 |
| `2026-07` | July 2026 |

Bulk editors and quick-edit placeholders use comma-separated lists such as `2026-06, 2026-07`.

### Month-aware frontend logic

When a visitor selects **July**, any yacht listing **2026-07** among booked months should reflect an unavailable treatment—typically labelled using your **Booked label** text setting and excluded from the active browsing stack until filters change.

### Interpretation

Think of booked months as **explicit blackout periods you maintain**. Months **not** listed remain treated as available within the selector’s browsing rules—subject to your operational truth offline.

> **NOTE:** The frontend derives availability from **stored booked months**, not from external calendars unless you synchronise data elsewhere before publishing here.

---

## Managing Extra Features

### Extra features list

Administrators maintain canonical labels under **Settings → Yacht Selector → Lists → Extra Features**. Yacht editors then pick from those values instead of inventing free-text chaos.

### Frontend rendering

Features surface as chips or rows on cards until layout limits gently truncate overflow—keeping lists concise preserves elegance.

### Consistency importance

Guests comparing yachts subconsciously scan consistent wording (“WiFi”, not “wifi/WIFI/internet bundle”). Duplicates in settings confuse editors (“Jacuzzi” vs “Hot tub”)—pick one label.

### Example labels

| Canonical label | Notes |
| ---------------- | ----- |
| WiFi | Match spelling your guests expect. |
| Water toys | Umbrella label when jetskis/tenders roll together. |
| Generator | Important for remote itineraries—say so plainly. |
| Stabilizer | Mention stabilisers consistently across fleet entries. |

> **TIP:** Periodically audit yacht posts for rogue spellings that slipped past validation—imports sometimes introduce variants.

---

## Managing Crew Members

### Crew content structure

Crew live as their own WordPress content entries managed by the plugin so you can reuse people across yachts without cloning biography blocks manually.

### Multiple crew support

Assign several crew members to one yacht when rotations or couples share duties—guests may switch active crew when provided.

### Frontend crew selection

Visitors interacting with the selector choose among assigned crew (dropdown-style UX when multiple crew exist). Associated URLs update accordingly.

### Online / offline behaviour

Recording **online start/end times** (24-hour `HH:MM` pairs) lets the UI infer whether someone should appear reachable **now**. Tools flagged as online-sensitive therefore disable politely outside those windows.

### Relationship to yachts

Crew never float alone on the selector—they must be **assigned** per yacht to influence contact tiles.

### Communication methods

Each crew member may expose different URLs per tool—WhatsApp for one, corporate calendar for another—while defaults exist at the tool level (see [Contact Tools Guide](./contact-tools-guide.md)).

---

## Assigning Crew to Yachts

### Single crew

Straightforward: assign one crew member; visitors always see that profile when opening contact flows.

### Multiple crew

Assign several IDs in priority order your editorial workflow prefers—guests pick who they believe they are messaging.

### Frontend selector behaviour

The UI reflects whichever crew member is active:

- Tool URLs prefer **crew-specific links** when configured.  
- Online/offline cues update based on that crew member’s schedule.

### Active crew switching behaviour

Changing crew mid-session refreshes tool destinations so guests never land on the wrong individual accidentally—provided URLs were entered accurately.

---

## Managing Frontend Text Labels

Editable strings live under **Settings → Yacht Selector → Frontend Texts**.

### Common controls

| Setting area | Guest-visible role |
| ------------ | ------------------- |
| Watch-related button | Calls attention to deeper media/detail viewing. |
| Book button | Often tied to opening crew/contact pathways—rename if you prefer “Enquire” or “Charter request”. |
| Call button | Signals crew outreach—match regional tone (“Ring the crew”). |
| Booked label | Short badge text when a month is unavailable. |
| Country **All** label | Usually “All”, “Every destination”, etc. |
| Empty state | Friendly guidance when filters eliminate every yacht. |
| Crew section titles | Premium framing above bios + tools. |
| Online / offline lines | Status sentences beneath icons (optional). |

### Placeholder `{crew_member}`

Several status templates accept **`{crew_member}`**, replaced automatically with the active crew person’s name:

| Template idea | Example output |
| ------------- | -------------- |
| `Currently on board: {crew_member}` | *Currently on board: Elena Marin* |
| `Reach {crew_member} instantly` | *Reach Elena Marin instantly* |

Keep placeholders exactly `{crew_member}`—spacing and braces matter.

### Practical examples

| Scenario | Copy tweak |
| -------- | ---------- |
| Luxury tone | Replace “Book Now” with “Request availability”. |
| Broker-led fleets | Empty state: “No yachts match—contact our brokers for alternatives.” |
| Night operations | Offline text: “We reply within one business day.” |

---

## Admin Workflow Example

Follow this cadence when onboarding a new yacht end-to-end:

1. **Create the yacht post** — Draft title + slug aligned with marketing naming.  
2. **Assign location** — Pick country parent + optional port child in the location taxonomy.  
3. **Upload images** — Set featured image; add override only when specialised cropping is needed.  
4. **Set booked months** — Enter comma-separated `YYYY-MM` values reflecting charter commitments.  
5. **Add features** — Tick curated extras from settings-driven lists.  
6. **Assign crew** — Link one or more crew records with accurate schedules and URLs.  
7. **Configure tools** — Confirm global defaults plus crew overrides so links resolve everywhere.  
8. **Preview frontend selector** — Visit the shortcode page logged out (or incognito) and confirm filtering, imagery, and crew panel behaviour.

---

## Admin Checklist

Before announcing a fleet update:

- [ ] **Featured image** exists for each yacht (or deliberate placeholder acceptable only temporarily).  
- [ ] **Location taxonomy** assigned—country at minimum.  
- [ ] **Availability / booked months** reviewed after bookings close or seasons shift.  
- [ ] **Features** cleaned—no duplicate spellings across yachts.  
- [ ] **Crew assigned** with reachable URLs and realistic online windows.  
- [ ] **Contact tools tested** on mobile and desktop (tap-to-call, messaging schemes).  
- [ ] **Frontend preview** checked after caches purge—especially labels + empty states.

---

## Common Mistakes

| Mistake | Impact |
| ------- | ------ |
| **Duplicate ports** under multiple spellings | Country filters behave oddly; editors lose confidence picking terms. |
| **Inconsistent country naming** | “GR” vs “Greece” duplicates confuse assignment workflows. |
| **Invalid month format** (`June 2026`, `06/2026`) | Availability ignores malformed entries—stick to `YYYY-MM`. |
| **Missing crew tool URLs** | Tiles grey out or refuse navigation—guests bounce silently. |
| **Poor image quality** | Grainy hero shots undermine premium positioning. |
| **Inconsistent feature naming** | Chips read sloppy (“wifi”, “Wi-Fi”)—clean lists quarterly. |

> **TIP:** Run through the [Troubleshooting](./troubleshooting.md) page whenever editors swear “the plugin broke”—often data hygiene resolves it faster than engineering tickets.

---

Continue with:

- [User Guide](./user-guide.md)  
- [JSON Import Guide](./json-import-guide.md)  
- [Contact Tools Guide](./contact-tools-guide.md)  
- [Frontend Guide](./frontend-guide.md)  
- [Troubleshooting](./troubleshooting.md)  

← [Help documentation index](./README.md)
