# Artup AI - Brand Identity Repository

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Brand Established](https://img.shields.io/badge/Brand_Established-September_13,_2025-blue.svg)](https://github.com/artup-ai/artup-ai-id)
[![Type: Visual_Identity](https://img.shields.io/badge/Type-Visual_Identity-blueviolet.svg)](https://github.com/artup-ai/artup-ai-id)

## 🎯 Brand Scope

This repository defines the **visual brand identity** for **Artup AI** (logo, symbol container, screenshot evidence, and structural asset framework). It complements the separate textual/wordmark repository:

- Canonical wordmark & typography: https://github.com/artup-ai/artup-ai-wordmark
- Visual assets & usage evidence (this repo): https://github.com/artup-ai/artup-ai-id

**Established:** September 13, 2025 (UTC)  
**Planned First Public Tag:** `v1.0.0` *(to be created)*  
**Initial Commit Hash:** `794ba6a45de18aa7a56e3593f0d698258eacca27`  
**Legal Role:** Public timestamp proof for visual identity elements  
**Evidence Chain:** Commit history + `CHANGELOG.md` + `EVIDENCE.md`  
**Time Standard:** All dates UTC unless noted.

---

## 🚀 Brand Purpose

Visual assets support rapid recognition, product credibility, and a verifiable priority claim for eventual trademark filings while remaining minimal until final design lock-in.

---

## 📁 Repository Structure

```
artup-ai-id/
├── README.md            ← Core visual identity evidence file
├── LICENSE              ← MIT + proprietary brand carve‑out
├── CHANGELOG.md         ← Evolution & milestone ledger
├── assets/              ← Visual assets
│   ├── logo.png                 ← 500×500 transparent PNG logo
│   ├── logo-symbol.svg          ← Scalable mark symbol
│   └── screenshot.png           ← Product / site screenshot
└── 需求.md               ← Original internal requirements (Chinese)
```

---

## 🧱 Asset Status (Current)
| Asset | Purpose | Current State | Next Step |
|-------|---------|---------------|-----------|
| `logo.png` | Primary logo | Present | Hash + document in EVIDENCE.md |
| `logo-symbol.svg` | Symbol / mark | Present | Hash + document in EVIDENCE.md |
| `screenshot.png` | Real‑use evidence | Present | Hash + document in EVIDENCE.md |

After hashing: update `EVIDENCE.md` table; consider CHANGELOG entry if this represents transition from placeholder state (version bump e.g., `1.1.0`).

---

## 🎨 Color & Wordmark Relationship
The authoritative **color palette, semantic tokens, and wordmark usage rules** live in the wordmark repository. This visual repo MUST NOT redefine palette semantics; it implements them.

Monochrome policy for the wordmark (deep black `#0D0D0D` or white on dark backgrounds) still applies inside composite logo lockups.

---

## 📅 Legal Timeline
- **2025-09-13**: Visual identity repository initialized (structure)
- **(Post-push)**: Tag `v1.0.0` created referencing initial commit
- **(Current)**: Core logo, symbol, screenshot now present (hash logging pending)

---

## 📜 Legal & Licensing
This repository helps establish **public prior use** of visual brand components. Real assets now constitute proprietary visual expressions protected under trademark / trade dress principles.

### Licensing Boundary
| Category | Examples | License | Notes |
|----------|----------|---------|-------|
| Structural docs | README, CHANGELOG | MIT | Reusable text (no trademark grant) |
| Actual assets | logo.png, logo-symbol.svg | Proprietary | Usage requires permission |
| Screenshot evidence | screenshot.png | Proprietary | Proof of use / not generic stock |
| Brand name / wordmark | "Artup AI" | Proprietary | See wordmark repo |
| Hash ledger | EVIDENCE.md entries | MIT (format) | Data evidences provenance |

Refer to wordmark repository `LICENSE` + `TRADEMARK_POLICY.md` for canonical policy.

### Trademark Positioning
This repository + wordmark repository jointly form the layered evidence model: text-first → visual expansion. All goodwill accrues to Artup AI. No endorsement or affiliation may be implied by third-party nominative use.

---

## 🔐 Evidence Plan
Update `EVIDENCE.md` with:
- Initial commit hash (after push)
- Tag hash
- SHA-256 for each asset

Example hash command:
```
shasum -a 256 assets/logo.png assets/logo-symbol.svg assets/screenshot.png > asset-hashes.txt
```
Integrate results into `EVIDENCE.md` asset table.

### Evidence Pointers (Populate After First Push)
- Initial commit hash: `<PENDING_COMMIT_HASH>`
- Tag `v1.0.0` hash: `<PENDING_TAG_HASH>`
- Asset hashes: (pending computation)

---

## 🔗 Related Repositories
- Wordmark & palette (canonical): https://github.com/artup-ai/artup-ai-wordmark
- This identity repo (visual layer): https://github.com/artup-ai/artup-ai-id

---

## 🛠️ Update Workflow
1. Compute asset hashes & update `EVIDENCE.md`
2. Decide if introduction of real assets = version increment (e.g., `1.1.0`)
3. Add CHANGELOG entry if versioned
4. Create/sign tag
5. Cross-link from product site

---

## 📬 Contact
Maintainer / Legal: legal@artup.ai  
General Inquiries: (pending website form)  
Security / Abuse: legal@artup.ai

---

## 📄 License
MIT for structural/documentation components. Brand name, logos, and distinctive visual trade dress remain proprietary. See `LICENSE` for carve‑out.

---

*If conflicts occur, the wordmark repository and `EVIDENCE.md` serve as authoritative evidence anchors.*