Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# JSON Import Guide

Bulk JSON import helps teams **load or refresh many yachts at once** from **Settings → Yacht Selector → JSON Import** (paste into the textarea or upload a `.json` file, then run the import action your screen provides).

This guide follows the **current JSON contract** used by Yacht Selector. When in doubt, validate against a small sample before importing hundreds of rows.

**Table of contents**

- [What JSON Import Is For](#what-json-import-is-for)
- [Supported JSON Format](#supported-json-format)
- [Required Structure](#required-structure)
- [Recommended Fields](#recommended-fields)
- [Minimal Example](#minimal-example)
- [Full Example](#full-example)
- [Field Reference](#field-reference)
- [Country and Port Structure](#country-and-port-structure)
- [Availability Format](#availability-format)
- [Decimal Fields](#decimal-fields)
- [Features Array](#features-array)
- [CTA Structure](#cta-structure)
- [Validation Rules](#validation-rules)
- [Create vs Update Logic](#create-vs-update-logic)
- [Image Handling](#image-handling)
- [Common Mistakes](#common-mistakes)
- [Import Best Practices](#import-best-practices)
- [Large Dataset Recommendations](#large-dataset-recommendations)

---

## What JSON Import Is For

| Use case | Benefit |
| -------- | ------- |
| **Bulk yacht import** | Seed a fleet quickly instead of hand-entering every field. |
| **Structured dataset ingestion** | One canonical file can drive staging and production updates. |
| **Faster setup workflow** | Agencies ship a JSON pack alongside creative assets. |
| **Migration from external systems** | Export from spreadsheets or legacy CMS fields into JSON, then import. |
| **Repeatable imports** | Re-run imports when pricing, availability, or specs change—matching logic ties rows back to existing posts when possible. |

### What happens during import

- The importer **creates new yacht posts** or **updates posts it recognises** from earlier imports (see **Create vs Update Logic**).  
- Values pass through **normalisation**: types are coerced, invalid entries are dropped, lists are de-duplicated where applicable.  
- **New model or feature labels** encountered during import can be **added automatically** to your plugin option lists so editors see them in dropdowns afterward—keep source data intentional to avoid noisy lists.  
- **Invalid JSON** at the root level aborts the whole operation safely—nothing partial is saved from a broken file structure.  
- Once structure validates, row-level issues typically **skip bad fragments** (for example malformed months) rather than crashing the entire batch.

> **NOTE:** Import updates **WordPress content** for your configured yacht post type. It does **not** replace booking systems, CRM records, or external calendars.

---

## Supported JSON Format

### Rules

1. The **root value must be a JSON array**.  
2. **Each element must be an object** representing one yacht.  
3. Objects cannot be replaced by strings or numbers.

### VALID example

```json
[
  {
    "title": "Sea Horizon",
    "country": { "name": "Turkey", "slug": "turkey" }
  }
]
```

### INVALID examples

**Root is an object instead of an array** — rejected.

```json
{
  "yachts": [
    { "title": "Sea Horizon" }
  ]
}
```

**Root array contains non-objects** — rejected.

```json
[
  "Sea Horizon",
  { "title": "Valid Craft" }
]
```

> **WARNING:** When validation fails at the root or row-type level, the importer keeps the **previously saved** JSON snapshot (if any) and shows an error in the admin UI.

---

## Required Structure

### Minimum practical fields

To produce a **published yacht post** via import you need at least:

| Priority | Field | Why |
| -------- | ----- | --- |
| Essential | **`title`** | Without a title the importer skips creating/updating the row entirely. |
| Strongly recommended | **`country`** object (`name` + `slug`) | Location drives taxonomy assignment; missing country data falls back to an **Unknown** placeholder term—fine for staging, but yachts **without a real country hierarchy may not appear** in the public selector because the frontend hides yachts lacking proper location resolution. |
| Recommended | **`port`** object | Adds the child location term under the country when supplied. |
| Recommended | **`booked`** or **`availability`** array | Powers month-aware “booked” behaviour on the frontend. |

### Dimensions & model

| Field | Role |
| ----- | ---- |
| **`model`** | Matched against your **Model options** list when possible; otherwise stored using the cleaned label from JSON. |
| **`length` / `beam`** | Decimal-friendly specification fields (see **Decimal Fields**). |

### Optional fields

Many keys are optional—if omitted, related meta may simply stay empty until edited manually. Optional does **not** mean “ignored when present”: supplied values still normalise and save.

---

## Recommended Fields

| Field | Type | Recommended | Description |
| ----- | ---- | ----------- | ----------- |
| `title` | string | Yes | Post title; required for create/update. |
| `description` | string | Suggested | Post content (HTML allowed after sanitisation). |
| `image` | string (URL) | Suggested | Stored as import image URL metadata; selector cards still prefer WordPress-uploaded images (see **Image Handling**). |
| `url` | string (URL) | Suggested | Stable external/source URL for matching repeat imports; saved as metadata. |
| `country` | object | Yes | `{ "name", "slug" }` parent location term. |
| `port` | object | Optional | `{ "name", "slug" }` child term under country. |
| `availability` | array | Suggested | Alias for booked months when `booked` omitted (`YYYY-MM` strings). |
| `booked` | array | Suggested | Months treated as unavailable (`YYYY-MM`). |
| `model` | string | Suggested | Matched to Model options when possible. |
| `length` | number / string | Optional | Decimal length. |
| `beam` | number / string | Optional | Decimal beam. |
| `engine` | string | Optional | Engine summary. |
| `build_year` | integer / string | Optional | Whole year. |
| `refit_year` | integer / string | Optional | Whole year. |
| `cabins` | integer / string | Optional | Whole number. |
| `guests` | integer / string | Optional | Whole number. |
| `crew` | integer / string | Optional | Crew count; whole number. |
| `priority` | integer / string | Optional | Higher sorts earlier on the selector. |
| `features` | array of strings | Optional | Amenities; aligned to Extra features list when possible. |
| `cta` | object | Not imported | Not part of the JSON import map today; use permalinks + contact tools for outbound actions (see **CTA Structure**). |

---

## Minimal Example

Smallest illustration that still validates structurally (expand country data before expecting public visibility):

```json
[
  {
    "title": "Demo Yacht",
    "country": {
      "name": "Turkey",
      "slug": "turkey"
    },
    "port": {
      "name": "Bodrum",
      "slug": "bodrum"
    }
  }
]
```

---

## Full Example

Realistic single-yacht payload including availability, features, and URLs:

```json
[
  {
    "title": "Lucky You",
    "description": "<p>Spacious flybridge gulet with crew-led charters along the Aegean coast.</p>",
    "url": "https://example.com/yachts/lucky-you",
    "image": "https://example.com/media/lucky-you-hero.jpg",

    "country": {
      "name": "Turkey",
      "slug": "turkey"
    },

    "port": {
      "name": "Bodrum",
      "slug": "bodrum"
    },

    "booked": ["2026-06", "2026-07", "2026-08"],

    "model": "Motor Yacht",
    "length": 28.5,
    "beam": 6.2,
    "engine": "2x280hp",
    "build_year": 2018,
    "refit_year": 2021,
    "cabins": 4,
    "guests": 10,
    "crew": 4,
    "priority": 90,

    "features": ["Internet", "TV", "Jetski"]
  }
]
```

---

## Field Reference

### `title`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Names the yacht post. |
| Type | String (non-empty required). |
| Example | `"North Star"` |
| Frontend | Headline on cards and thumbnails. |

### `description`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Long-form narrative content. |
| Type | String (HTML permitted; sanitised on save). |
| Example | `"<p>Family-friendly layout...</p>"` |
| Frontend | Available wherever the theme surfaces post body content; selector cards focus on structured meta. |

### `image`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Records the marketing image URL supplied by your export. |
| Type | String URL. |
| Example | `"https://cdn.example.com/yachts/hero.jpg"` |
| Frontend | Stored on the post for reference; **selector imagery prefers WordPress attachments** (featured image or admin “card image”). See **Image Handling**. |

### `country`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Creates or reuses the **parent** location term. |
| Type | Object with `name` and `slug`. |
| Example | `{ "name": "Greece", "slug": "greece" }` |
| Frontend | Drives country filtering on the selector rail. |

### `port`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Optional **child** location under the imported country. |
| Type | Object with `name` and `slug`. |
| Example | `{ "name": "Athens", "slug": "athens" }` |
| Frontend | Shows inside specification blocks when present. |

### `availability` / `booked`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Lists months treated as **booked / unavailable** for that yacht. |
| Type | Array of `YYYY-MM` strings. |
| Example | `["2026-06", "2026-07"]` |
| Frontend | Month selector compares guest choice against this list to dim or hide cards. |

Either key works: if `booked` is missing, `availability` is honoured the same way.

### `model`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Describes yacht type/model line. |
| Type | String. |
| Example | `"Sailing Catamaran"` |
| Frontend | Specification row; aligns with **Model options** when names match case-insensitively. |

### Dimensions (`length`, `beam`)

| Aspect | Detail |
| ------ | ------ |
| Purpose | Structural measurements. |
| Type | Number **or** numeric string (comma decimals accepted). |
| Example | `28.5`, `"28,5"` |
| Frontend | Specification grid; stored as normalised numeric strings. |

### `engine`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Propulsion summary. |
| Type | String. |
| Example | `"Twin Volvo Penta D11"` |
| Frontend | Specification row. |

### Years (`build_year`, `refit_year`)

| Aspect | Detail |
| ------ | ------ |
| Purpose | Launch and refit storytelling. |
| Type | Integer or numeric string **without decimals**. |
| Example | `2018` |
| Frontend | Specification row; invalid values are skipped. |

### `cabins`, `guests`, `crew`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Capacity metrics. |
| Type | Integer or numeric string **without decimals**. |
| Example | `4`, `"10"` |
| Frontend | Capacity columns on cards; malformed numbers drop safely. |

### `priority`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Ordering weight inside the selector dataset. |
| Type | Integer (`0` allowed). |
| Example | `120` |
| Frontend | Higher priority yachts appear earlier when multiple yachts compete. |

### `features`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Amenities list. |
| Type | Array of strings. |
| Example | `["WiFi", "Jacuzzi"]` |
| Frontend | Feature chips; duplicates collapse after normalisation. |

### `url`

| Aspect | Detail |
| ------ | ------ |
| Purpose | Canonical external listing URL for deduplication + auditing. |
| Type | String URL. |
| Example | `"https://broker.example.com/listings/4521"` |
| Frontend | Not automatically rendered as a guest-facing button unless your editorial workflow maps it elsewhere; matching uses this field first when updating repeat imports. |

### `cta` object (conceptual)

The visitor-facing dataset can expose watch-style targets, but **JSON import does not currently map a `cta` object**. After import, primary “watch” style behaviour uses each yacht’s **WordPress permalink** from the data provider. Plan manual edits or theme integration if you require bespoke outbound URLs per button.

---

## Country and Port Structure

### Hierarchy behaviour

- **`country`** corresponds to the **parent** taxonomy term.  
- **`port`** corresponds to the **child** term nested under that country.  

### Unknown fallback

If country data is unusable, the importer creates or attaches an **Unknown / unknown** fallback pair so rows still receive taxonomy assignments—treat this as a **signal to clean data**, not a production-ready geography.

### Stable slug recommendations

| ✅ GOOD | ❌ BAD |
| ------- | ------ |
| `"slug": "turkey"` | `"slug": "Türkiye "` (trailing space breaks matching) |
| `"slug": "bodrum"` | Mixing `"bodrum-marina"` and `"bodrum_marina"` unintentionally |
| Lowercase ASCII slugs | Changing slug every import (creates orphan terms) |

> **TIP:** Align slug spelling with what SEO landing pages already use to prevent duplicate geography terms.

---

## Availability Format

### Requirements

- Months must match **`YYYY-MM`** (`^\d{4}-\d{2}$`).  
- Use zero-padded months (`2026-07`, not `2026-7`).

### Valid examples

```json
"booked": ["2026-06", "2026-07"]
```

```json
"availability": ["2026-12"]
```

### Invalid examples (silently skipped entries)

```json
["July 2026", "06/2026", "2026-13", 202607]
```

### Frontend relationship

When visitors choose **July 2026**, any yacht listing `"2026-07"` inside booked months reflects an unavailable state—typically labelled using your **Booked label** setting.

---

## Decimal Fields

- **`length`** and **`beam`** accept decimals.  
- Strings may use **comma** or **dot** decimal separators (`"28,5"` → `28.5`).  
- Values store as normalised numeric strings internally.

### Examples

```json
"length": 28.5,
"beam": "6,2"
```

Non-numeric strings drop to empty meta rather than forcing zero.

---

## Features Array

| Rule | Detail |
| ---- | ------ |
| Structure | JSON array of strings. |
| Matching | Each entry compares case-insensitively against **Extra feature options**; known labels adopt the canonical spelling from settings. |
| Unknown labels | Still saved using the cleaned import text (then de-duplicated list hygiene applies). |
| Duplicates | Collapsed after sanitisation—avoid feeding redundant chips intentionally. |

### Example

```json
"features": ["WiFi", "wifi", "Water Toys"]
```

Normalises toward consistent casing/spelling where matches exist.

---

## CTA Structure

Although JSON import **does not consume** a `cta` block today, operators often plan datasets around three conceptual channels:

| Concept | Typical intent |
| ------- | -------------- |
| `watch_video` | Link to brochure video or virtual tour. |
| `video_call` | Link to live consultation or FaceTime-friendly destination. |
| `schedule` | Link to Calendly, HubSpot meetings, or operator scheduling pages. |

### Practical guidance

- Supply **fully qualified HTTPS URLs** wherever possible.  
- Keep query strings encoded (`?subject=` etc.).  
- Implement these operationally via **contact tools + crew URLs** until/unless import expands—see [Contact Tools Guide](./contact-tools-guide.md).

---

## Validation Rules

| Issue | Behaviour |
| ----- | --------- |
| Malformed JSON syntax | Entire import aborted; prior saved snapshot retained. |
| Root not an array | Same as above. |
| Item not an object | Entire import aborted (validation stops at first invalid row index). |
| Invalid URL fields (`url`, `image`) | Value discarded for that field; other fields still save. |
| Invalid booked months | Ignored individually; valid siblings still save. |
| Wrong numeric types | Strings convertible to numbers succeed when patterns match; otherwise skipped. |
| Duplicate features after cleanup | Reduced automatically. |

> **NOTE:** Row-level forgiveness assumes structural validation already passed; fix structural errors before troubleshooting individual fields.

---

## Create vs Update Logic

### Matching order

1. **`url`** — When provided, matches an existing yacht post that already stores the same import source URL in metadata.  
2. **`title`** — Falls back to exact title equality among candidate posts returned by WordPress search for that title string.

### Duplicate prevention intent

- Imports **should not blindly spawn duplicates** when the same logical yacht is re-uploaded—provided `url` or stable titles remain consistent.

### Title behaviour

- Changing titles without preserving `url` may create a **second post** because matching might fail—coordinate rename workflows carefully.

### Future-friendly external IDs

There is **no dedicated external-ID column** in JSON today. Teams needing hardened deduplication should keep **`url`** stable or maintain editorial discipline around titles until a future schema adds explicit IDs.

---

## Image Handling

| Stage | Behaviour |
| ----- | --------- |
| Import | Valid `image` URLs persist as **metadata** on the yacht post. |
| Selector display | Public cards prioritise **uploaded media**: card image override → featured image → neutral placeholder. |
| Failure cases | Broken URLs simply fail sanitisation for storage; they do not crash import. |

> **WARNING:** After JSON import, **upload a featured image or card override** in WordPress if you expect hero photography on the selector immediately—do not assume remote URLs auto-attach as WordPress media today.

---

## Common Mistakes

| Mistake | Symptom |
| ------- | ------- |
| Root JSON object instead of array | Entire import rejected. |
| Month strings like `"Jun 2026"` | Months ignored silently. |
| Inconsistent slugs (`bodrum` vs `bodrum-tr`) | Duplicate geography terms. |
| Broken `https://` links | Field skipped. |
| Duplicate features with different spelling | Harder analytics; clean lists first. |
| Decimal guests (`10.5`) | Rejected—counts must be integers. |
| Expecting `cta` JSON to configure buttons | Not imported—configure via WordPress + tools instead. |

---

## Import Best Practices

1. **Stable slugs** for geography—think multi-year operations.  
2. **Clean URLs** (`https`, no stray spaces).  
3. **Naming discipline** for models/features so matching succeeds.  
4. **Validate JSON** locally (`jq`, VS Code, jsonlint) before uploading.  
5. **Standard months** strictly `YYYY-MM`.  
6. **Review Unknown fallbacks** immediately after import.  
7. **Assign imagery** inside WordPress post editors post-import when needed.

---

## Large Dataset Recommendations

| Practice | Reason |
| -------- | ------ |
| Import **small batches** on staging | Catch structural mistakes cheaply. |
| Pilot **5–10 yachts** before hundreds | Confirms taxonomy + matching assumptions. |
| **Spot-check frontend** after each batch | Ensures availability + imagery expectations hold. |
| Keep **database backups / exports** | Large imports are easier to roll back with snapshots. |
| Document **source-of-truth workflow** | Prevent editors from fighting imports with manual edits unknowingly. |

---

Continue with:

- [Admin Guide](./admin-guide.md)  
- [Contact Tools Guide](./contact-tools-guide.md)  
- [Frontend Guide](./frontend-guide.md)  
- [Troubleshooting](./troubleshooting.md)  

← [Help documentation index](./README.md)
