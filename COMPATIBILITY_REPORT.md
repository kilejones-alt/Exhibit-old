# Exhibit- compatibility report — 2026-09-08

Baseline reviewed: `kilejones-alt/stopantizionismexhibition` main at commit `447268f24e2d9501d261f90f4f6bed885a272a61`.

## Confirmed integration points

- `index.html` loads `final.js` after `site.js`.
- `antisemitism.html` loads `final.js` after `gallery.js`.
- `exhibition.html` loads `final.js` after `gallery.js`.
- `index.html` contains `.home-source-context`, the target used for Naya's current Three Eras homepage copy.
- `exhibition.html` contains `.era-libels-section` with the existing three-libels taxonomy: Settler-Colonialism, Apartheid, Genocide.
- `exhibition.html` uses the existing exhibit geometry targeted by the production layer: `.exhibition-section`, `.exhibit-art-column`, `.art-box`, `.museum-frame`, `.gallery-image`, `.art-caption-title`, `.art-caption-date`, and `.info-panel`.
- Existing EN/HE/RU controls, audio, responsive images, and full-screen viewer remain owned by the baseline code; the overlay does not replace them.

## Locked curatorial constraints preserved

- Naya's current Three Eras thesis and September additions are not rewritten by the museum-upgrade layer.
- Wilhelm Marr receives added emphasis without changing the era framework.
- Natasha's existing timeline sequence remains intact; the upgrade adds wayfinding to it rather than replacing it.
- Colonialism / Apartheid / Genocide remain the three core antizionism libels.
- `Antizionist crimes` is not activated.
- Existing music remains opt-in and unchanged.
- No generated artwork is introduced.
- Missing or uncertain archival fields remain visibly unresolved rather than being invented.

## Known scope boundary

The September Naya additions and the new catalogue/wayfinding interface are currently English-first. Existing baseline EN/HE/RU content and controls are preserved, but this package should not be described as a completed translation of Naya's new material into Hebrew and Russian.

## GitHub status

The target repo `kilejones-alt/Exhibit-` is empty and reports push/admin permission through the connector, but both Contents API and Git Data write attempts return `403 Resource not accessible by integration`. No write has been made to either repository.
