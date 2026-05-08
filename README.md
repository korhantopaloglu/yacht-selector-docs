Status: Draft  
Version: v1.0  
Last updated: 2026-05-08  

---

# Welcome

This folder is the **help documentation hub** for the Yacht Selector WordPress plugin. These pages are written for people who run charter sites—not for reading source code. Use them on GitHub, in onboarding packs, or when training editors.

Technical contracts and architecture live separately under **[Documentation home](../README.md#technical-documentation)**.

---

## Documentation overview

| Document | Purpose |
| -------- | ------- |
| [User Guide](./user-guide.md) | What guests see, what the plugin does and does **not** do, and typical browsing flows |
| [Admin Guide](./admin-guide.md) | Settings, yachts, locations, **booked months**, crew, labels, and editorial workflows |
| [JSON Import Guide](./json-import-guide.md) | Bulk import format, validation, matching rules, and realistic payload examples |
| [Contact Tools Guide](./contact-tools-guide.md) | **Contact tools**, URL priority, placeholders, and channel-specific link patterns |
| [Frontend Guide](./frontend-guide.md) | Shortcode usage, **frontend selector** layout, **country selector**, **month selector**, **yacht cards**, **crew panel**, **availability** |
| [Troubleshooting](./troubleshooting.md) | Symptom-based fixes for common setup and runtime issues |

---

## Recommended reading paths

### For website administrators

1. [User Guide](./user-guide.md) — scope and guest experience  
2. [Admin Guide](./admin-guide.md) — configuration and content hygiene  
3. [Contact Tools Guide](./contact-tools-guide.md) — URLs, crew overrides, and testing  

### For import / migration workflows

1. [JSON Import Guide](./json-import-guide.md) — structure, **booked months** (`YYYY-MM`), and validation  
2. [Admin Guide](./admin-guide.md) — post types, locations, and fields that imports must satisfy  
3. [Troubleshooting](./troubleshooting.md) — import failures, duplicates, and missing yachts  

### For frontend / UX understanding

1. [Frontend Guide](./frontend-guide.md) — shortcode, layout, filters, **availability** states  
2. [Contact Tools Guide](./contact-tools-guide.md) — how tiles resolve when guests tap through  
3. [User Guide](./user-guide.md) — narrative explanation for brokers and charter desks  

### For support teams

1. [Troubleshooting](./troubleshooting.md) — checklists and fixes  
2. [Contact Tools Guide](./contact-tools-guide.md) — “wrong link” and offline behaviour  
3. [Admin Guide](./admin-guide.md) — where settings and labels live  

---

## Who this documentation is for

- **Site owners** configuring the plugin  
- **Content editors** maintaining yachts, locations, and crew  
- **Agencies** handing off sites with clear expectations  
- **Support staff** answering “why doesn’t this show?” tickets  

Developer-deep topics stay in [Project overview](../00-project-overview.md), not in these guides.

---

## Plugin scope reminder

**Yacht Selector is:**

- A **yacht browsing** system  
- A **frontend selector** interface (country + month context, **yacht cards**)  
- A **contact-routing** layer (**contact tools**, **crew panel**)  

**Yacht Selector is not:**

- A booking engine  
- A payment system  
- A CRM or shared inbox  

---

## Legacy reference

Advanced / bilingual URL notes: [Contact URL Help (Advanced)](../contact-url-help.md)

---

Continue with:

- [User Guide](./user-guide.md)  
- [Admin Guide](./admin-guide.md)  

← [Documentation home](../README.md)
