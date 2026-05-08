Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Contact Tools Guide

Contact tools turn yacht browsing into **real conversations**. This guide explains how administrators configure **communication channels**, how **URLs resolve** for each crew member, and how **online hours** interact with sensitive tools.

**Table of contents**

- [What Contact Tools Are](#what-contact-tools-are)
- [How Contact Tools Work](#how-contact-tools-work)
- [Default Tool URLs](#default-tool-urls)
- [Crew-Specific Tool URLs](#crew-specific-tool-urls)
- [URL Priority Rules](#url-priority-rules)
- [Online-Sensitive Tools](#online-sensitive-tools)
- [Supported URL Formats](#supported-url-formats)
- [Placeholder Support](#placeholder-support)
- [WhatsApp Examples](#whatsapp-examples)
- [Email Examples](#email-examples)
- [Phone Call Examples](#phone-call-examples)
- [Google Meet / Zoom / Microsoft Teams Examples](#google-meet-zoom-microsoft-teams-examples)
- [Calendly / Booking Examples](#calendly-booking-examples)
- [Telegram Examples](#telegram-examples)
- [FaceTime Examples](#facetime-examples)
- [Generic HTTPS Tools](#generic-https-tools)
- [Common Mistakes](#common-mistakes)
- [Best Practices](#best-practices)
- [Testing Checklist](#testing-checklist)

---

## What Contact Tools Are

| Idea | Detail |
| ---- | ------ |
| **Communication methods** | Phone, email, messaging apps, video bridges, scheduling pages—whatever destinations your charter desk actually monitors. |
| **Dynamic catalogue** | Tools live in WordPress as configurable entries; you add or retire channels without shipping new plugin code. |
| **Not hardcoded** | The selector reads whatever tools you defined and assigned—two fleets can run totally different contact mixes. |
| **Routing, not hosting** | Yacht Selector **does not** send WhatsApp messages, place PSTN calls, or host Zoom meetings. It opens the **visitor’s device or browser** at the URL you supplied—your external platform handles the conversation. |

> **TIP:** Treat contact tools as premium signage: crisp labels, tested URLs, zero ambiguity about who responds.

---

## How Contact Tools Work

### Visitor journey

1. Guest explores yachts and opens the **crew panel** from the card actions.  
2. They choose a **contact tool** tile (WhatsApp, Call, Schedule, etc.—your naming).  
3. The page **resolves** which URL applies for that yacht + active crew member + tool definition.  
4. The browser or OS opens **Mail**, **Phone**, **WhatsApp Web/App**, **Calendar**, or another HTTPS destination.

### Runtime resolution order

For each visible contact tile the effective URL is chosen like this:

| Step | Source | Result |
| ---- | ------ | ------ |
| **1** | Crew-specific URL saved on the active crew member for that tool slug | Used when present and allowed by tool rules. |
| **2** | Default URL configured on the contact tool itself | Used when no crew override exists. |
| **3** | Neither URL exists—or rules block the tool | Tile behaves as **disabled / no navigation** so guests are not sent into broken links. |

### Online-sensitive layering

Some tools also check **crew presence** and **assignment** (see **Online-Sensitive Tools**). Those checks happen **after** the URL is chosen: even a valid URL stays inactive when rules say the crew member should not expose that channel right now.

---

## Default Tool URLs

Every contact tool can carry a **site-wide default URL**—useful for shared destinations:

| Scenario | Example default |
| -------- | ---------------- |
| Generic WhatsApp Business inbox | `https://wa.me/442079876543` |
| Corporate enquiries landing page | `https://www.example.com/enquiry` |
| Operations inbox | `mailto:ops@example.com` |

Defaults kick in whenever a crew member leaves their override blank but should still expose the tile.

> **NOTE:** Defaults are **global per tool**. Crew overrides win whenever you need personal routing.

---

## Crew-Specific Tool URLs

Each crew profile stores optional URLs **per tool slug**—perfect when captains, brokers, or concierge desks answer different channels.

| Persona | Typical override |
| ------- | ---------------- |
| **Captain** | Personal WhatsApp (`https://wa.me/905551234567`) |
| **Sales manager** | Personal Calendly (`https://calendly.com/alex-demo/30min`) |
| **Concierge** | Telegram (`https://t.me/concierge_alias`) |

When guests switch active crew (multi-crew yachts), the selector reloads **that crew’s URLs** immediately—no page refresh required.

---

## URL Priority Rules

### Priority stack

1. **Crew-specific URL** (if saved for that tool).  
2. **Default tool URL**.  
3. **Disabled tile** if still unresolved or blocked by sensitivity rules.

### Scenario

| Setting | Behaviour |
| ------- | --------- |
| Tool default = company WhatsApp | Everyone shows the company line until overridden. |
| Captain overrides WhatsApp | Captain-specific chat opens; other crew fall back to default unless they add overrides too. |
| Sensitive video tool + offline captain | Tile disables **even if** a URL exists—guest sees polite inactive styling instead of a dead-end call. |

---

## Online-Sensitive Tools

| Concept | Meaning |
| ------- | ------- |
| **Flag per tool** | Administrators mark whether a tool should respect crew availability. |
| **Sensitive tools** | Disable when crew is **offline** relative to configured hours, or when required assignment rules fail. |
| **Non-sensitive tools** | Stay active whenever a resolved URL exists—even at night—because they might point to always-on forms or ticketing pages. |

### Realistic examples

| Tool | Sensitive? | Behaviour sketch |
| ---- | ----------- | ---------------- |
| Live WhatsApp chat | Often **yes** | Avoid promising instant replies while crew sleeps. |
| Static enquiry form | Often **no** | Guests can submit anytime; ops replies later. |
| Personal mobile `tel:` | Often **yes** | Prevent midnight dial attempts. |
| Shared scheduling link | Depends | Sensitive if you only honour bookings during staffed hours. |

> **WARNING:** Sensitive tools also honour whether the crew member **selected** that tool for their profile—unselected sensitive tiles stay disabled even when online.

---

## Supported URL Formats

The plugin sanitises URLs using WordPress rules plus common calling schemes. Prefer complete, standards-based strings.

| Scheme | Typical use | Example snippet |
| ------ | ----------- | ---------------- |
| `https://` | Web apps, WhatsApp Web links, meeting invites | `https://wa.me/491701234567` |
| `mailto:` | Email compose | `mailto:crew@example.com` |
| `tel:` | Dialer | `tel:+442079876543` |
| `facetime:` | Apple FaceTime video/audio targets Apple IDs or numbers | `facetime:+442079876543` |
| `facetime-audio:` | Audio-first FaceTime on supported Apple builds | `facetime-audio:+442079876543` *(verify after saving—some environments strip uncommon schemes)* |

### Why completeness matters

Browsers reject malformed destinations. Always include:

- Scheme (`https://`, `mailto:`, `tel:`)  
- Proper encoding for query strings (`%20` for spaces, etc.)  
- International phone prefixes (`+90`, `+44`)

### GOOD vs BAD

| ✅ GOOD | ❌ BAD |
| ------- | ------ |
| `https://wa.me/905551112233` | `wa.me/905551112233` |
| `mailto:crew@example.com` | `crew@example.com` |
| `https://meet.google.com/abc-defg-hij` | `meet.google.com/abc-defg-hij` |
| `tel:+905551112233` | `+90 555 111 22 33` (spaces/parentheses break many workflows) |

### FaceTime audio vs video

Apple distinguishes video (`facetime:`) and audio variants on some devices. Use the scheme your Apple ecosystem expects and **test on real hardware**—visitor devices vary.

---

## Placeholder Support

### Crew status lines (`{crew_member}`)

Under **Settings → Yacht Selector → Frontend Texts**, the **Currently on board** and **Currently offline** templates accept **`{crew_member}`**. At runtime the selector swaps that token for the **active crew member’s name** when showing status copy inside the crew panel.

**Before (template):**

```
Currently on board: {crew_member}
```

**After (guest view):**

```
Currently on board: Captain Elena Marin
```

### Tool URLs and yacht context

> **NOTE:** Contact-tool URLs (defaults and crew overrides) are stored and opened **as you type them**. Yacht Selector **does not** automatically replace tokens such as `{post_id}`, `{yacht_id}`, or `{permalink}` inside those URLs today.

**Practical implication:**

| If you want… | Do this… |
| ------------ | -------- |
| Yacht-specific Calendly query strings | Paste the **fully composed URL** into each crew override or tool default (or maintain separate tools per campaign). |
| Tracking parameters referencing a permalink | Manually copy the live WordPress yacht URL from the browser when building marketing links. |

**Illustrative manual composition (not automatic):**

```
Before editing:
https://calendly.com/demo-charters?a1=YACHT_PERMALINK_PLACEHOLDER

After you paste the real page URL manually:
https://calendly.com/demo-charters?a1=https%3A%2F%2Fwww.example.com%2Fyachts%2Flucky-you%2F
```

Reserve `{crew_member}` for **status copy**, not for tool URLs, unless future releases document otherwise.

---

## WhatsApp Examples

### Simple chat trigger

```
https://wa.me/905551112233
```

### Prefilled UTF-8 message (encoded)

Raw intention:

```
Hello! I'm interested in Lucky You for July.
```

Encoded URL:

```
https://wa.me/905551112233?text=Hello%21%20I%27m%20interested%20in%20Lucky%20You%20for%20July.
```

### Tips

- Use **country code + number** without leading zeros inside `wa.me`.  
- Avoid spaces, dashes, or parentheses inside the numeric portion.  
- Keep marketing copy short—some devices truncate extremely long `text` parameters.

---

## Email Examples

### Basic compose window

```
mailto:crew@example.com
```

### Subject line only

```
mailto:crew@example.com?subject=Yacht%20availability%20request
```

### Subject + body (encoded)

```
mailto:crew@example.com?subject=Lucky%20You%20enquiry&body=Hello%20crew%2C%20please%20confirm%20July%20weeks.
```

### Tips

- Encode spaces (`%20`), commas (`%2C`), and ampersands (`%26`).  
- Keep bodies concise—mailto URLs have practical length limits on some mobile mail apps.

---

## Phone Call Examples

```
tel:+442079876543
```

| Tip | Why |
| --- | --- |
| Leading `+` country code | Ensures international routing on carriers worldwide. |
| Remove decorative spacing | Some Android skins mishandle spaces inside `tel:` URLs. |
| Test on iOS + Android | Certain OEM dialers interpret extensions differently. |

Mobile Safari and Chrome generally hand off `tel:` links straight to the native dialer.

---

## Google Meet / Zoom / Microsoft Teams Examples

Always paste the **full invite URL** generated by the conferencing provider—guests should land directly inside the meeting lobby.

```
https://meet.google.com/xxx-yyyy-zzz
```

```
https://zoom.us/j/1234567890?pwd=secretstring
```

```
https://teams.microsoft.com/l/meetup-join/19%3ameeting_guid
```

> **TIP:** Avoid shortened vanity links unless you trust they resolve quickly on mobile data—guest patience is thin during charter enquiries.

---

## Calendly / Booking Examples

### Basic scheduling page

```
https://calendly.com/your-team/30-minute-charter-chat
```

### UTM parameters for analytics

```
https://calendly.com/your-team/demo?utm_source=yacht-selector&utm_medium=crew-panel&utm_campaign=bodrum-july
```

### Yacht-aware scheduling links

Because automatic `{permalink}` insertion is **not** applied to tool URLs, **paste the encoded yacht URL yourself** when your scheduler supports query parameters:

```
https://calendly.com/your-team/chat?name=Lucky%20You&location=https%3A%2F%2Fwww.example.com%2Flucky-you%2F
```

Always verify the scheduler accepts those parameter names—each vendor differs.

---

## Telegram Examples

### Username DM link

```
https://t.me/ConciergeAlias
```

### Prefilled message (`start` payload—limited length)

```
https://t.me/ConciergeAlias?start=LuckyYouJuly
```

Telegram converts `start` payloads to bot commands—confirm your bot workflow before relying on them.

---

## FaceTime Examples

### Video call target

```
facetime:+442079876543
```

### Audio-only variant (Apple ecosystem)

Some teams document `facetime-audio:` URLs—availability depends on OS version and whether Apple recognises the scheme when URLs are saved through WordPress sanitisation. **Always save and immediately test** from the admin preview link.

| Consideration | Guidance |
| ------------- | -------- |
| Apple-only | Windows/Android guests may need an alternate HTTPS tool. |
| Privacy | Publish numbers only when acceptable for public marketing. |

---

## Generic HTTPS Tools

Use HTTPS links for:

| Use case | Example |
| -------- | ------- |
| CRM enquiry forms | `https://crm.example.com/forms/lucky-you` |
| Custom booking requests | `https://www.example.com/request-quote` |
| Live brochure decks | `https://pitch.example.com/decks/lucky-you` |

HTTPS guarantees TLS encryption in-browser—critical for premium positioning.

---

## Common Mistakes

| Mistake | Why it hurts |
| ------- | ------------- |
| Omitting `https://` | Browser treats link as relative path → 404 on your own domain. |
| Raw email without `mailto:` | Nothing launches when tapped. |
| WhatsApp numbers with spaces | Some browsers fail to parse `wa.me` segments. |
| Broken query strings (`?` duplicated, unencoded `&`) | Servers ignore parameters or reject requests. |
| Paragraph-length WhatsApp `text=` blobs | Encoding fails or UI truncates. |
| Duplicate tools named “Call” vs “Phone” | Guests hesitate—pick one vocabulary. |
| Assuming `{permalink}` auto-fills | URLs stay literal—leading to broken templating strings. |

---

## Best Practices

1. **Stable URLs** — Avoid weekly-changing short links unless ops can keep WordPress in sync.  
2. **Manual QA** — Click every tool from iOS + Android + desktop quarterly.  
3. **Human-readable labels** — “Schedule a survey call” beats ambiguous icons alone.  
4. **Concise prefilled messages** — Respect mobile UX.  
5. **Encode deliberately** — Use reliable encoders or VS Code extensions before pasting.  
6. **Mind placeholders** — `{crew_member}` belongs to status templates; URLs expect finished strings.  
7. **Avoid double routing** — Don’t chain redirects through three trackers unless necessary—latency kills conversions.

---

## Testing Checklist

| Check | Pass criteria |
| ----- | ------------- |
| Tile opens correct destination | Matches spreadsheet-of-record URLs. |
| Mobile behaviour | Tap launches native apps without Safari blocking dialogs unexpectedly. |
| Crew override | Switch crew profiles—URLs flip appropriately. |
| Offline simulation | Toggle online windows—sensitive tools disable politely. |
| Sensitive assignment | Crew missing tool assignment shows inactive sensitive tiles. |
| Encoding | Query strings survive copy/paste from notes apps without corruption. |
| HTTPS validity | TLS certificates trusted on guest networks (no mixed-content warnings). |

---

Continue with:

- [User Guide](./user-guide.md)  
- [Admin Guide](./admin-guide.md)  
- [Frontend Guide](./frontend-guide.md)  
- [Troubleshooting](./troubleshooting.md)  

Additional advanced examples (mixed Turkish/English reference): [Contact URL Help (Advanced)](../contact-url-help.md)

← [Help documentation index](./README.md)
