# Profile redesign

## Accepted direction

- Structure: banner, concise summary, selected work, my skills, current focus, connect.
- Banner: Variant 1, Layered Glass, selected in the design discussion.
- Visual direction: near-black and charcoal, restrained cyan accents, white typography, geometric glass panels.
- Use native Markdown for project descriptions, skills and links. The banner and summary use coordinated image assets; the summary is an editable SVG panel with the full wording in alt text, as requested in the visual refinement.
- GitHub controls the surrounding theme and native text styling. Avoid inline CSS, scripts and layouts that rely on fixed desktop columns.
- Use vertical content flow on narrow screens. Verify dark and light themes before finishing.
- No sample projects, invented metrics, unsupported skill claims or unverified contact destinations in the published profile.

## Implementation sequence

1. **Complete — foundation:** inspect repository; archive the old README and all 17 existing assets; replace the live README with a minimal title and hidden section markers; establish asset directories and record this plan.
2. **Complete — banner:** add the exact selected desktop Layered Glass artwork as an optimized JPEG plus a matching mobile companion; inspect previews at 850 px and 350 px; embed with responsive picture markup and descriptive alt text. See `docs/banner-production.md` for dimensions, provenance and validation boundaries.
3. **Complete — summary:** present the user-approved introduction in a dark SVG panel with cyan accents, separate desktop/mobile layouts and the full wording in alt text. Original wording is preserved.
4. **Complete — selected work:** present the user's chosen Equity Trading Simulation, NativeShift and Engineering Team repositories as three consistent, full-width entries. Project names, descriptions, highlights, stack labels and links are editable HTML in README.md; only small decorative cyan icons are images.
5. **Complete — skills and current focus:** add four editable skill groups supported by featured-repository documentation/code and three concise focus areas aligned with those projects. Use native HTML tables, inline technology labels and existing cyan icons; avoid proficiency ratings and unsupported technologies.
6. **Complete — assembly and contact:** add an editable Connect card with a matching cyan link icon and user-confirmed LinkedIn/email destinations and the GitHub repositories link. Replace fixed table-cell width hints with percentage widths, retain the six-section order and consistent heading/spacing patterns. The user explicitly supplied the public email and LinkedIn URL.
7. **Partially verified — validation:** live GitHub-rendered HTML, eight image URLs and hashes, three project links, contact destinations and desktop/mobile image-scale previews pass. Full browser desktop/mobile overflow, breakpoint and light/dark visual checks remain blocked: both browser and native computer-use tools report Transport closed. See `docs/final-validation.md`.

Proceed one step at a time. Steps 1 through 6 are complete. Step 7 has passed its HTTP/source and image-scale checks; full browser rendering validation remains outstanding.

## Files

- `README.md`: public profile.
- `assets/banner/`: optimized desktop and mobile Layered Glass banner assets.
- `assets/summary/`: editable desktop and mobile SVG summary panels.
- `assets/projects/`: small decorative SVG icons; no project text is embedded in images.
- `docs/selected-work.md`: editing guidance and source references for project descriptions.
- `docs/skills-and-focus.md`: evidence and maintenance guidance for skills and current focus.
- `assets/connect/`: decorative cyan connection icon.
- `docs/contact-and-layout.md`: contact provenance and assembly checks.
- `docs/final-validation.md`: passed checks, evidence boundaries and remaining visual checks.
- `docs/profile-redesign.md`: accepted decisions and progress.
- `archive/pre-redesign/README.md`: exact previous README.
- `archive/pre-redesign/assets/`: exact previous asset blobs, keeping relative image references usable in the archived README.

## Recovery

The pre-redesign main commit is `e59cfa128a3d677767452df53e98163c6207176c`.
The original README blob is `e9eef2849e706157f62d0ac1e0f95a0c194ae23f`.
All previous files remain in the archive and Git history. To restore, copy the archived README and assets back to the repository root in a new commit; history rewriting is unnecessary.
