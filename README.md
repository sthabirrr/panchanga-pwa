# Madhva Panchangam — Offline Vedic Almanac & Mantra PWA

> An installable mobile Progressive Web App providing multi-matha daily panchangam, guided Sandhyavandanam mantras, and shlokas.  
> **Author:** Sthavir Kiran Kulkarni · **Source Access:** Private (View-Only on Request) · **License:** All Rights Reserved

---

## 1. Problem Statement
Traditional panchangam calendars are distributed as dense, multi-hundred-page annual PDFs that are painful to search on a phone, lack multi-matha support in a single clean interface, and rarely work smoothly offline.

---

## 2. Proposed Solution
Build a fast, offline-first mobile Progressive Web App (`React 18` + `TypeScript`) supporting both Uttaradi Matha and Rayara Matha calendars alongside cleanly formatted daily Sandhyavandanam guidance and shlokas backed by verified annual almanac sources.

---

## 3. What Was Created
- **Multi-Matha Daily Panchangam PWA:** Offline-capable mobile web app displaying accurate daily tithi, nakshatra, yoga, karana, and festival highlights across Uttaradi & Rayara Matha traditions.
- **Guided Sandhyavandanam & Shlokas Reader:** Clean, readable devotional text interface crafted for comfortable daily mobile reading with smooth motion transitions.
- **Verified Almanac Data Pipeline:** Grounded strictly in verified 2026–2027 regional & Sanskrit panchangam PDF references (zero hallucinated dates).

### Interface Preview

![Madhva Panchangam — Offline Vedic Almanac PWA Preview](./screenshots/preview-1.png)

---

## 4. Tools & Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend Stack** | `React 18` · `TypeScript` · `Tailwind CSS` · `Framer Motion` |
| **Distribution & Data** | `Progressive Web App (Service Worker / Offline)` · `Verified 2026–2027 Almanac Sources` |

---

## 5. Top-Level Architecture Overview
Madhva Panchangam bridges traditional cultural knowledge with modern mobile-first frontend engineering — turning dense annual reference PDFs into a calm, instantaneous, offline-capable daily companion.

```mermaid
flowchart LR
    PDF["Verified 2026-2027 Almanac References"] --> DATA["Structured Multi-Matha Calendar Data"]
    DATA --> PWA["React 18 + TypeScript + Framer Motion PWA"]
    PWA --> USER["Offline Daily Panchangam & Guided Mantras (Mobile)"]
```

---

## 🔒 Protected Project Vault — Request Read-Only Access

To protect intellectual property and prevent unauthorized copying, full source repositories are kept **private**.  
Recruiters, hiring managers, and collaborators reviewing my resume can request **read-only, view-only access** (downloads and copying disabled) to curated files directly:

> **👉 [Request Read-Only Access to Curated Files & Previews](https://drive.google.com/drive/folders/1NL9NwO8QfbkYWYCK0KloFmtf8agD1E1_?usp=sharing)**  
> *Included upon approval:* Curated mobile UI screenshots, component architecture overview, and selected read-only TypeScript excerpts.  
> *How it works:* Click the link → click **Request Access** → I review your request and click **Approve** → you receive view-only access directly.  
> *Prefer email or a live codebase walkthrough?* Reach me at [sthavirkk@gmail.com](mailto:sthavirkk@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sthavir/).

---

<sub>Copyright © 2026 Sthavir Kiran Kulkarni. All Rights Reserved. See <a href="./LICENSE">LICENSE</a>.</sub>
