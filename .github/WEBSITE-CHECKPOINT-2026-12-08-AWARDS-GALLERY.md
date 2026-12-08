# IAHSS Website Checkpoint — 2026 Awards and Holiday Photos
Updated: 2026-12-08

## Current milestone
Corrections prepared on `codex/2026-awards-gallery-review`, based on the current `main` site. Nothing from this branch has been merged into production.

## Authoritative project
- Repository: https://github.com/iahsscfc/iahss-central-florida
- Production site: https://www.iahss-cfc.org/
- Review branch: `codex/2026-awards-gallery-review`
- Changed pages: `index.html`, `event-holiday-2026.html`

## Changes
- Replaced empty/generic homepage awards area with four award recipient profiles and the David Goodman appreciation plaque.
- Added five downloadable PDFs: four public-safe nomination writeups (contact and submission fields omitted) and one PDF transcribing David Goodman's plaque.
- Added one non-duplicate award photo per recipient/profile; the four recipient images include their award and the associated chapter presentation/nominator group. David's plaque is shown with its appreciation entry.
- Expanded the Dec. 4 holiday slideshow from 30 to 58 distinct event photos, with manual controls and auto-advance. The profile images are excluded from the slideshow.
- Replaced the holiday page award button with a link to the homepage awards section.
- Photos are served from the source Google Drive files using public read-only image links. Original nomination PDFs remain private.

## Verification
- Verified award narratives against their source nomination forms; public PDFs contain the narrative and recipient/nominator labels, not nominee/nominator contact details or submission IDs.
- Confirmed the selected award image files have public reader access; a gallery image's permission metadata reports public reader access.
- Confirmed repository updates landed on the review branch. Visual preview and production deployment remain pending David's review.

## Safeguards
- No crop or edits to source photos.
- The existing homepage layout and holiday slideshow controls are retained.
- Production `main` has not been changed.

## Next three steps
1. Open the branch preview and visually check mobile/desktop layouts, each image, and PDF download links.
2. If approved, merge the review changes into `main` and verify the live site.
3. If a Drive image link fails in preview, move only the affected selected image into repository assets and update its reference.

## Recommended execution mode
Codex or Work with the GitHub and Google Drive connections available; the current connected GitHub and Drive tools were used for these edits.
