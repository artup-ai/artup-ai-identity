# Artup AI Brand Assets

This directory contains the **official visual brand assets** for Artup AI.

## Files

### `logo.png`
- **Description**: Primary Artup AI logo
- **Specs**: 500×500 transparent PNG
- **Usage**: Main brand representation across platforms
- **Status**: Present (hash pending)

### `logo-symbol.svg`
- **Description**: Icon / mark variant
- **Specs**: Vector, scalable, clean paths
- **Usage**: Favicons, app icon base, constrained space
- **Status**: Present (hash pending)

### `screenshot.png`
- **Description**: Product or website screenshot (evidence of active use)
- **Legal Value**: Demonstrates real deployment (supports priority & continuous use)
- **Status**: Present (hash pending)

## Hash Procedure (Pending)
Generate and record SHA-256 hashes:
```bash
shasum -a 256 assets/logo.png assets/logo-symbol.svg assets/screenshot.png > asset-hashes.txt
```
Then copy values into `EVIDENCE.md` asset table.

## Integrity & Updates
- Replace assets only on meaningful revision (version bump in `CHANGELOG.md`)
- Keep filenames stable to maintain downstream references
- Record new hash after any change (append dated log entry in `EVIDENCE.md`)

## Brand Guidelines Snapshot
- Wordmark monochrome only (`#0D0D0D` or `#FFFFFF` on dark backgrounds)
- Avoid unauthorized recoloring or adding effects (glows, gradients) to core mark
- Maintain clear space ≥ symbol height

Full palette / semantic token rules: wordmark repository.

## Legal
These files are proprietary visual expressions. MIT license does **not** grant reuse rights for logo or symbol forms.

References:
- Wordmark & palette: https://github.com/artup-ai/artup-ai-wordmark
- Trademark policy: See this repo `TRADEMARK_POLICY.md` (stub → canonical)
- Evidence ledger: `../EVIDENCE.md`
- License carve‑out: `../LICENSE`

## Contact
legal@artup.ai

---
Last Reviewed (UTC): 2025-09-14