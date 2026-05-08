Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Troubleshooting

Most Yacht Selector issues trace back to **WordPress configuration**, **content gaps**, or **caching**—not defects in guest browsers. Work through the sections below methodically before escalating.

For URL-specific debugging, also read the [Contact Tools Guide](./contact-tools-guide.md). For bulk data problems, see the [JSON Import Guide](./json-import-guide.md).

**Table of contents**

- [Introduction](#introduction)
- [No yachts are visible](#no-yachts-are-visible)
- [Country selector is empty](#country-selector-is-empty)
- [Month availability looks wrong](#month-availability-looks-wrong)
- [Images are not showing](#images-are-not-showing)
- [Contact tool does not open](#contact-tool-does-not-open)
- [Crew appears offline](#crew-appears-offline)
- [JSON import fails](#json-import-fails)
- [Duplicate yachts after import](#duplicate-yachts-after-import)
- [Settings changes do not appear](#settings-changes-do-not-appear)
- [Tool opens wrong link](#tool-opens-wrong-link)
- [Mobile-specific issues](#mobile-specific-issues)
- [Basic debugging checklist](#basic-debugging-checklist)

---

## Introduction

This guide helps **admins, agencies, and support teams** diagnose common symptoms on live sites. Yacht Selector reflects what you publish—fixing data, URLs, or caches resolves the majority of tickets.

---

## No yachts are visible

### Possible causes

| Cause | Why it hides yachts |
| ----- | ------------------- |
| **Wrong post type selected** | Plugin queries the CPT configured under **Settings → Yacht Selector**—yachts stored elsewhere never load. |
| **Draft / private yachts** | Only **published** yachts enter the selector dataset. |
| **Missing location taxonomy** | Normalisation skips yachts without resolvable country/port data—nothing renders publicly. |
| **Shortcode absent / typo** | Page never asks WordPress to output the selector. |
| **Aggressive filters** | Country + month together may eliminate everything until widened. |

### Diagnostic checklist

- [ ] Correct shortcode on the page (`[ys_yacht_selector]` or `[yacht_selector]`).  
- [ ] Active post type matches where yachts are edited.  
- [ ] At least one yacht is **Published**.  
- [ ] Published yachts include valid **country** assignments.  
- [ ] **Country selector** reset to **All** for sanity check.  
- [ ] Month chosen is not eliminating entire fleet via booked logic.

### Solution steps

1. Open **Settings → Yacht Selector** → confirm post type + taxonomy slug.  
2. Edit a yacht → assign **country** (and port if used) → **Publish**.  
3. Reload frontend with cache bypass (`Cmd+Shift+R` / `Ctrl+Shift+R`).  
4. Still empty? Temporarily switch themes or disable optimisation plugins to rule out script blocking.

---

## Country selector is empty

### Possible causes

| Cause | Detail |
| ----- | ------ |
| **No parent country terms** | Fleet never imported geography or editors skipped taxonomy. |
| **Taxonomy slug mismatch** | Settings slug must match registered taxonomy slug—typos break assignments. |
| **All yachts lack countries** | Rail builds from dataset—empty fleet ⇒ empty chips. |

### Fixes

1. Verify taxonomy exists under **Posts → yacht type → Location** (labels vary).  
2. Assign **parent country terms** to yachts.  
3. After bulk imports, confirm countries were not left on **Unknown** placeholders indefinitely.  
4. Flush persistent caches so menu rails rebuild.

---

## Month availability looks wrong

### Possible causes

| Cause | Example symptom |
| ----- | --------------- |
| **Malformed months** | `July 2026` saved instead of `2026-07` → ignored. |
| **Empty booked data** | Yacht always appears available—even when ops knows otherwise. |
| **Stale imports** | Old JSON re-import forgot to refresh booked arrays. |

### Valid vs invalid examples

| ✅ Accepted | ❌ Ignored |
| ----------- | --------- |
| `2026-06` | `06/2026` |
| `2026-12` | `2026-13` (invalid month) |

### Fix workflow

1. Edit yacht → booked months field → enforce `YYYY-MM`.  
2. Re-import JSON only after validating arrays (see JSON guide).  
3. Remember density visuals summarise fleet trends—card-level truth still comes from each yacht’s booked list.

---

## Images are not showing

### Possible causes

| Cause | Notes |
| ----- | ----- |
| **No featured image** | Selector prefers uploaded WordPress imagery for hero shots. |
| **Card override broken** | Invalid attachment ID clears override silently. |
| **Remote import URL only** | JSON may store an image URL for reference but **attachments** still drive live cards—upload media when expecting immediate visuals. |
| **CDN / hotlink blocks** | Rare when using local media; common when referencing blocked remote assets improperly. |

### Image priority (guest view)

1. Dedicated **card image** attachment (when set and valid).  
2. **Featured image**.  
3. Neutral **placeholder** graphic.

### Fix workflow

Upload/repair attachments per yacht, save, purge caches, retest mobile.

---

## Contact tool does not open

### Possible causes

| Cause | Detail |
| ----- | ------ |
| **Invalid URL** | Sanitisation drops unsafe strings—tile stays disabled. |
| **Missing scheme** | Plain emails or naked domains fail to launch apps. |
| **Sensitive tool offline** | Expected behaviour—tile disables outside configured hours. |
| **No crew assignment / selection rules** | Sensitive tools require crew context—misconfiguration disables tiles. |

### GOOD vs BAD URL examples

| ✅ GOOD | ❌ BAD |
| ------- | ------ |
| `https://wa.me/905551112233` | `wa.me/905551112233` |
| `mailto:crew@example.com` | `crew@example.com` |
| `tel:+442079876543` | `+44 207 987 6543` pasted without `tel:` |

### Fix workflow

1. Open **Contact Tools** definitions → confirm defaults.  
2. Open **Crew** profiles → confirm overrides + selected tools.  
3. Paste URLs into a fresh browser tab—if they fail manually, WordPress cannot rescue them.

---

## Crew appears offline

### Possible causes

| Cause | Detail |
| ----- | ------ |
| **Online window misconfigured** | Hours stored incorrectly (`HH-HH` pattern) → crew treated offline. |
| **Timezone misunderstanding** | Visitors assume local time; compare against configured crew windows. |
| **Sensitive tools only** | Offline messaging may still show while WhatsApp tiles disable—by design. |

### Clarification

Offline states **intentionally gate online-sensitive tools** so guests are not promised instant voice replies at 03:00 local time.

### Fix workflow

Adjust crew hours, retest inside/outside window, educate brokers what offline means visually.

---

## JSON import fails

### Possible causes

| Symptom root | Detail |
| ------------ | ------ |
| **Malformed JSON** | Trailing commas, unescaped quotes. |
| **Wrong root shape** | Object wrapper instead of array. |
| **Invalid rows early** | Importer validates structure before proceeding—first invalid object aborts. |

### Validation tips

1. Paste into `jsonlint.com` or VS Code validator.  
2. Confirm root `[ ... ]` brackets.  
3. Import five-row smoke file before production megafiles.  
4. Read admin error strings—they cite syntax vs structural problems distinctly.

Full rules: [JSON Import Guide](./json-import-guide.md).

---

## Duplicate yachts after import

### Why duplicates appear

Matching prefers **`url`** metadata when consistent; otherwise **exact post titles** among search candidates decide updates. Changing both between imports invites duplicates.

### Recommendations

- Keep **`url`** stable across reimports whenever possible.  
- Avoid renaming titles without intentional migration strategy.  
- Merge duplicates manually if legacy data drifted.

---

## Settings changes do not appear

### Possible causes

| Layer | Fix |
| ----- | --- |
| **Page cache** | Purge WordPress object cache / hosting cache. |
| **CDN** | Invalidate edge caches for selector pages. |
| **Browser** | Hard refresh or private browsing. |
| **Multisite** | Confirm edits occurred on correct subsite. |

### Refresh playbook

1. Save settings → confirm success notice.  
2. Purge plugin/host caches.  
3. CDN partial purge targeting `/charter-fleet/` style URLs.  
4. Retest incognito.

---

## Tool opens wrong link

### Priority order (stock behaviour)

1. **Crew-specific URL** for active crew + tool.  
2. **Default tool URL**.  
3. **Disabled tile** if unresolved.

### Common misreads

| Situation | Explanation |
| --------- | ----------- |
| Expected company link but saw personal | Crew override superseded default—by design. |
| Expected personal link but saw company | Override blank ⇒ fallback default fired. |
| Odd characters in URL | Encoding mistakes—rewrite carefully (see Contact Tools guide). |

> **NOTE:** Tool URLs do **not** auto-expand `{permalink}`-style tokens today—wrong destinations often mean a literal malformed string was saved.

---

## Mobile-specific issues

| Symptom | Likely cause | Mitigation |
| ------- | ------------- | ---------- |
| Tap ignored | Theme overlay intercepting touches | Adjust z-index stacking in theme CSS cautiously. |
| WhatsApp opens browser only | Device lacks native app | Expected fallback—provide HTTPS web URL variant if critical. |
| `tel:` prompts scary warnings | Browser security feature | Normal—inform guests tapping calls directly. |
| Pop-up blocked | Rare for same-tab navigations | Ensure links are legitimate `https`/`mailto`/`tel` schemes without abused `_blank` hacks. |

---

## Basic debugging checklist

Final pass before filing escalations:

- [ ] Shortcode present (`ys_yacht_selector` / `yacht_selector`).  
- [ ] Yachts **published** under configured CPT.  
- [ ] **Countries assigned** (not indefinitely “Unknown”).  
- [ ] **Featured or card imagery** uploaded for hero shots.  
- [ ] **Booked months** use `YYYY-MM`.  
- [ ] **Contact tools** tested logged-out on mobile + desktop.  
- [ ] **URLs include schemes** (`https://`, `mailto:`, `tel:`).  
- [ ] **Caches purged** after changes.  
- [ ] Browser devtools console free of unrelated theme JavaScript fatal errors.

---

Continue with:

- [User Guide](./user-guide.md)  
- [Admin Guide](./admin-guide.md)  
- [Frontend Guide](./frontend-guide.md)  
- [Contact Tools Guide](./contact-tools-guide.md)  
- [JSON Import Guide](./json-import-guide.md)  

← [Help documentation index](./README.md)
