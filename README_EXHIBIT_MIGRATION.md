# Exhibit- production overlay

Target repository: `kilejones-alt/Exhibit-`
Source baseline: current `main` of `kilejones-alt/stopantizionismexhibition` at commit `447268f24e2d9501d261f90f4f6bed885a272a61`.

## Non-negotiable content constraints preserved

- The existing public exhibition repository remains untouched.
- Naya's September 3 working content remains the content authority for the new additions.
- Natasha's requested Antizionist and Antisemitism timelines are retained; this overlay does not delete, reorder, or rewrite timeline events.
- Natasha's Islamic and Western transmission chronology is not overwritten by the UX layer.
- The three antizionist libels remain Colonialism, Apartheid/Racism, and Genocide/Nazism.
- Wilhelm Marr receives added emphasis through the Naya content layer.
- `Antizionist crimes` remains deferred and is not activated.
- Existing audio, languages, supplied historical imagery, viewer behavior, and exhibition identity are retained.
- No generated imagery is introduced.

## What this overlay changes

- Adds Naya's September content and ten working-catalogue images.
- Adds museum wayfinding and a discreet object/chronology index.
- Gives existing objects permanent anchors and copyable direct links.
- Makes archival/provenance material discoverable instead of silently hidden when meaningful content exists.
- Adds the catalogue structure Naya requested: Object / Creator / Historical setting / Archive.
- Marks incomplete archival records as incomplete rather than inventing sources.
- Reduces repeated card styling and makes art/document objects more visually dominant.
- Varies object scale based on source aspect ratio and resolution.
- Reduces reverse-scroll/replay animation after an object or room has already been encountered.
- Raises touch targets to 44px and strengthens focus-visible behavior.
- Keeps the New York / Third Era project information intact but marks it semantically as project/about material rather than changing its content.

## Apply only to the new repo

1. Make `Exhibit-` an exact copy of the current `stopantizionismexhibition` baseline. Do not alter the original repository.
2. Copy every file in this overlay package to the root of `Exhibit-`.
3. Open `final.js` in `Exhibit-` and append the complete contents of `APPEND_TO_FINAL_JS.txt` to the end. Do not replace the existing `final.js`.
4. Commit the changes on `Exhibit-` only.

The ChatGPT GitHub connector currently reports push/admin access to `Exhibit-` but GitHub returns `403 Resource not accessible by integration` for actual writes. That is why this package is an overlay rather than a direct commit.

## Rights / verification status

The ten new Naya images are included because they are part of the current working exhibit material. Catalogue fields deliberately preserve unresolved status. A holding institution, permanent source, accession/catalogue identifier, and rights/credit line should be attached wherever the working document has not yet supplied one.
