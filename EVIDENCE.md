# Artup AI Visual Identity Evidence Index

This file provides a **minimal ledger** of time-based and hash-based evidence for the Artup AI *visual* identity repository. It complements the **textual / wordmark** repository evidence.

## 1. Scope
Covers: introduction and integrity of logo (`logo.png`), symbol (`logo-symbol.svg`), and screenshot (`screenshot.png`).

## 2. Baseline State (Initialization)
- Date (UTC): 2025-09-13
- Initial state: Structural repository created (pre-asset stage)

## 3. Asset Introduction (Current)
- Date (UTC): 2025-09-14
- Assets now present: `logo.png`, `logo-symbol.svg`, `screenshot.png`
- Next action: Compute and record SHA-256 hashes

## 4. Commit & Tag Evidence
| Item | Value |
|------|-------|
| Initial commit hash | `794ba6a45de18aa7a56e3593f0d698258eacca27` |
| Commit timestamp | `2025-09-14 01:28:29 +0800` |
| Evidence commit hash | `34b30f6...` (asset hashes & documentation) |
| Tag `v1.0.0` hash | `b62d42b3e40d270e5b79c2970464dffc84ad19ea` |

## 5. Asset Hashes (Recorded 2025-09-14)
Command executed:
```
shasum -a 256 assets/logo.png assets/logo-symbol.svg assets/screenshot.png
```
Result table:
| File | SHA-256 |
|------|---------|
| assets/logo.png | `0667f0198823795ca0a235ec61c842d37ca727a52c17f19fe6102a054ec92b9d` |
| assets/logo-symbol.svg | `392c4689b42cdd3de9892b76f7cd4181b6190dd0f9599a280f987c15aa472464` |
| assets/screenshot.png | `c0a6bbd067ed4fe79099cc7af37af7c3d427bd9b5ac12dccd04658b0abccec91` |

## 6. Future Update Log (Template)
Append below with newest first:
```
### 2025-10-05
- Updated logo-symbol.svg (refined vector paths) new hash: <SHA256>
- CHANGELOG: Added 1.2.0 entry
```

## 7. Cross-References
- Wordmark & palette repository: https://github.com/artup-ai/artup-ai-wordmark
- Trademark policy (canonical): wordmark repo `TRADEMARK_POLICY.md`
- Local policy stub: `TRADEMARK_POLICY.md` (this repo)
- License carve‑out: `LICENSE`
- Evolution timeline: `CHANGELOG.md`

## 8. Integrity Notes
- Do not retroactively alter past hash entries; append new rows on change
- If an asset is replaced, record both old & new hash with date (keep chain)
- Consider signing future tags for cryptographic binding

## 9. Next Immediate Action
1. Push repository (if not yet public)
2. Populate commit + tag hashes
3. Generate and insert asset hashes
4. Decide if asset introduction warrants version bump (e.g., 1.1.0 if initial tag excluded them)

---
Last Reviewed (UTC): 2025-09-14  
Maintainer Contact: legal@artup.ai
