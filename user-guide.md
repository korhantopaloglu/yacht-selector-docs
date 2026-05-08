Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Yacht Selector User Guide

This guide is for **charter teams, yacht operators, website administrators, content editors**, and anyone explaining how visitors **browse yachts** on your site.

| Yacht Selector **is** | Yacht Selector **is not** |
| --------------------- | ------------------------- |
| A curated yacht browsing experience | A reservation checkout |
| A selector-style frontend | A payment gateway |
| A crew-aware contact-routing layer | A CRM or team inbox |

---

**Table of contents**

- [What is Yacht Selector?](#what-is-yacht-selector)
- [What Yacht Selector Does](#what-yacht-selector-does)
- [What Yacht Selector Does NOT Do](#what-yacht-selector-does-not-do)
- [Main Frontend Experience](#main-frontend-experience)
- [Browsing Yachts](#browsing-yachts)
- [Selecting Countries](#selecting-countries)
- [Selecting Months](#selecting-months)
- [Viewing Yacht Cards](#viewing-yacht-cards)
- [Opening Crew / Contact Options](#opening-crew-contact-options)
- [Common User Flow](#common-user-flow)
- [FAQ](#faq)

---

## What is Yacht Selector?

**Yacht Selector** is a WordPress plugin that adds an interactive **frontend selector** to your website—usually on a dedicated page via a **shortcode**. Visitors narrow the fleet by **country** and **month**, compare yachts on **yacht cards**, and open routes that lead to **your crew** or **contact tools** you configure.

### Purpose

The plugin helps you:

- Present yachts in a **clear, premium layout** instead of long static lists  
- Let guests **explore and compare** without overwhelming detail  
- Move interested visitors toward **real conversations**—call, message, video, scheduling—using links **you** control  

### Selector-style browsing

The layout behaves like a **selector**: one yacht is featured at the centre, with others visible at the sides so visitors sense variety while staying focused. They step forward or back with controls or gestures (depending on browser and device). The experience feels deliberate—suited to high-value charter browsing.

### Month-aware availability

Each yacht can carry **month-by-month availability information** that your team maintains (for example months marked as unavailable). When a visitor chooses a month, cards respond according to that data—often showing which yachts are **not available** for that period. This keeps browsing aligned with **how you sell charters**, without acting as a live global booking engine.

### Crew and contact interaction

Each yacht can surface **crew-focused messaging**: who is on board, whether someone is considered **online** during configured hours, and which **contact options** make sense for that yacht. The plugin organises this experience; it does not replace your charter agreements or how your team replies.

### External contact tools

Contact actions typically **open outside the web page**: messaging apps, phone dialers, email clients, or scheduling pages. Those destinations are defined in WordPress by administrators. Yacht Selector is the **front door**; your existing tools remain the **conversation venue**.

---

## What Yacht Selector Does

- **Yacht browsing** — Visitors move through your fleet using cards that combine imagery and key facts.

- **Country selector** — A country strip lets visitors focus on a region (for example Turkey or Croatia). Only yachts linked to that country in WordPress stay in the browsing set.

- **Month selector** — Guests pick **travel timing**. **Yacht cards** reflect **availability** (including **booked months**) based on data your team entered.

- **Yacht card interaction** — Visitors change the featured yacht using navigation controls, gestures where supported, or by tapping visible side cards—depending on how your site is configured.

- **Crew panel** — Primary actions open the **crew panel**, revealing narrative copy and **contact tools**.

- **Contact routing** — Each contact tile resolves to a URL—often **crew-specific** when provided, otherwise a **default** URL for that tool—so guests reach the right channel without hunting through footnotes.

- **External booking or scheduling flow** — When your setup uses scheduling or enquiry links, visitors continue **on the platform you chose** (for example a scheduling page or enquiry form). The plugin does not force a single vendor or workflow.

---

## What Yacht Selector Does NOT Do

| Topic | What to expect |
| ----- | --------------- |
| **Payments** | No checkout, cart, or card capture inside the plugin. Deposits and invoicing stay in your existing process. |
| **Internal reservations** | Confirmations, holds, and charter calendars are **not** stored as bookings inside WordPress by this plugin. |
| **Customer accounts** | Visitors do not log in to Yacht Selector itself (unless another plugin on your site adds accounts separately). |
| **Real-time booking engine** | Availability reflects **the information you maintain**. It is not automatic sync with every external portal unless you integrate that elsewhere. |
| **CRM functionality** | No built-in lead pipeline or ticket inbox. Follow-up stays in your CRM, inbox, or charter ops tools. |

> **NOTE:** Treat Yacht Selector as the **presentation and routing layer** on your website. Contracts, deposits, and operational truth stay in your charter workflow **outside** this plugin.

---

## Main Frontend Experience

Use this sequence when training staff or writing guest-facing FAQs:

1. **Visitor opens the selector page** — Filters appear across the top; yachts are staged in the main area.
2. **Browse countries** — They scan the country rail and tap the region that matches their plans.
3. **Select a month** — They choose when they hope to travel; cards react when recorded availability conflicts with that month.
4. **Review yacht cards** — They inspect imagery, headline specs, features, and primary actions for each yacht in focus.
5. **Open the crew panel** — They expand the crew story and see organised **contact tools** when they are ready to talk.
6. **Choose a contact channel** — They pick messaging, phone, email, scheduling—whatever your administrators exposed for that yacht and crew state.
7. **Continue outside the site** — The chosen option opens in the browser, an app, or the phone—where your team actually responds.

Charters still close **human-to-human**. The selector shortens the distance between curiosity and conversation.

---

## Browsing Yachts

### Yacht cards

Each yacht appears as a **card**: strong imagery, a clear title, and grouped detail so scanning feels natural on desktop or mobile.

### Yacht information

Cards summarise what charter guests and brokers alike care about—identity of the yacht, sense of scale, and positioning copy—without dumping raw spreadsheets online.

### Specifications

Typical specification rows cover items such as **model**, **dimensions**, **engine**, and **build / refit years** when your team has entered them. Exact labels may follow your site language.

### Features

**Extra features** (water toys, connectivity, entertainment, etc.) appear as concise highlights. Long lists may be truncated with a hint that more items exist—keeping the layout tidy.

### Capacity

Cabins, guests, and crew counts appear when provided, helping guests judge comfort at a glance.

### CTA buttons

Primary buttons often include actions such as **watch-related content**, **call the crew**, or **book-oriented prompts**—wording comes from your **frontend text settings**. These buttons either navigate within your site (for example a yacht detail URL) or open the **crew panel**, depending on configuration.

---

## Selecting Countries

### Country rail

Countries appear as a **horizontal strip** visitors can scroll on smaller screens. Each entry represents a region your fleet is tied to in WordPress.

### Dynamic filtering

Choosing a country **immediately narrows** which yachts remain visible. Yachts without that country simply drop out of the browsing set until the visitor widens the filter again.

### “All” option

The first entry is commonly labelled **All** (or similar). It clears the country filter so **every eligible yacht** returns—useful for visitors still comparing regions.

### How the country selector updates

When the country changes, the **frontend selector** updates which **yacht cards** are in play—**in the visitor’s browser**, without a full WordPress page reload. Counts, thumbnails, and the card deck stay aligned with the selected country.

> **NOTE:**  
> Stock behaviour uses **client-side filtering** over the yacht list already loaded with the page. If a country never appears in the rail, it usually means **no yachts are tagged** for that top-level location—not a guest mistake.

---

## Selecting Months

### Month selector

Months appear as a **scrollable rail**. Visitors tap or slide to pick the month that matches their charter window.

### Available vs unavailable logic

For each yacht, your team can record months that should behave as **unavailable** (often shown as “booked” or hidden—depending on setup). When someone selects **July**, yachts marked unavailable for July reflect that state so guests do not chase impossible weeks.

### Month-aware browsing

Month choice works together with country choice: guests typically **pair region + timing** before committing emotionally to a yacht.

### Monthly booking model

Think of this as a **planning aid**, not a guarantee of open inventory everywhere:

- Your office still confirms quotes, contracts, and logistics offline  
- Website data should be refreshed when charters close or seasons shift  

> **NOTE:** If month states look wrong, the fix is almost always **updated yacht data** in WordPress—not visitor error.

---

## Viewing Yacht Cards

### Images

Cards rely on **photography** to sell the experience. Side yachts may appear softened compared with the centre yacht so focus stays clear.

### Identity area

Title and short descriptive cues anchor **which yacht** guests are studying—critical when comparing sisterships.

### Specs

Structured rows communicate length, beam, propulsion, years—whatever your operations team maintains—so technical buyers stay confident.

### Features

Compact chips or lines showcase perks—ideal for families, events, or adventure-heavy charters—without clutter.

### Action buttons

Prominent buttons invite the next step—often tied to **watch**, **crew contact**, or **booking-oriented language** you customise.

### Availability state

When the chosen month conflicts with stored availability, guests should see a **clear unavailable treatment** (label or removal from the active deck—per configuration). Pair that transparency with encouragement to contact your team for alternatives.

---

## Opening Crew / Contact Options

### Crew panel

Tapping the relevant buttons opens a **crew-focused panel** layered over the card: richer narrative space plus organised contact tiles.

### Crew online / offline behaviour

If your team records **online hours**, the interface can reflect whether crew members appear reachable **right now**. Some contact options may only activate when crew are considered online—reducing frustration from unanswered chats.

### Multiple crew members

Yachts may list **more than one crew member**. Visitors can switch selection when provided so URLs and messaging align with the right person.

### Contact tools

Tiles correspond to **contact tools** your administrators configured—examples include phone, mail, messaging apps, or scheduling pages. Each launches or navigates according to the URL behind it.

### Fallback behaviour

When a crew-specific link is missing, a **default tool URL** may apply if your administrators set one. If neither exists, that tile may appear inactive—prompting your team to finish setup rather than disappointing guests silently.

For URL rules and examples, see the [Contact Tools Guide](./contact-tools-guide.md).

---

## Common User Flow

**Scenario:** A couple plans a summer charter along the Turkish coast.

1. They open your **Yacht Selector** page from the main navigation.  
2. In the **country rail**, they tap **Turkey** (or the listing that represents Bodrum within your taxonomy—often grouped under the country level).  
3. They choose **July** on the **month selector** to match school holidays.  
4. They swipe through **yacht cards**, comparing layout photography and capacity until one gulet stands out.  
5. They tap **Call the Crew** or **Book Now** (your labels may differ) to open the **crew panel**.  
6. Inside the panel they confirm **crew availability messaging**, then tap **WhatsApp** for a fast chat **or** **Calendly** (or similar) to grab a consultation slot.  
7. The conversation continues **inside WhatsApp or the scheduler**—contracts and deposits follow your normal charter ops process.

That journey illustrates the plugin’s sweet spot: **curiosity → clarity → contact**.

---

## FAQ

**Is this a booking system?**  
No. Yacht Selector helps guests browse and reach your team. Reservations and contracts happen through your existing charter workflow.

**Can users pay online through Yacht Selector?**  
No. There is no payment capture in the plugin.

**Can I use my own contact tools?**  
Yes. Administrators define tools and URLs in WordPress—WhatsApp links, phone numbers, email, scheduling pages, and more—within sensible URL formats.

**Can multiple crew members be assigned to one yacht?**  
Yes. When more than one crew member is linked, visitors may choose among them so messaging and links stay accurate.

**Does the plugin support external scheduling tools?**  
Yes. Scheduling URLs behave like any other contact link—they open the external service you configured.

**Can yachts be imported with JSON?**  
Bulk import is supported from the plugin’s **settings area** when your team uses the JSON workflow. Details live in the [JSON Import Guide](./json-import-guide.md).

**Can I filter yachts by month?**  
Yes. Choosing a month adjusts how cards reflect **recorded availability** for that period.

**Does the plugin support mobile devices?**  
Yes. Rails and cards are designed for touch scrolling and smaller screens. Exact polish follows your theme and hosting performance.

---

---

Continue with:

- [Admin Guide](./admin-guide.md)  
- [Frontend Guide](./frontend-guide.md)  
- [Contact Tools Guide](./contact-tools-guide.md)  
- [JSON Import Guide](./json-import-guide.md)  
- [Troubleshooting](./troubleshooting.md)  

← [Help documentation index](./README.md)
