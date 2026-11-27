# The Third Era

**Antizionism and the History of Jew-Hatred.** A STOP AZ digital exhibition.

A walk-through 3D gallery in the browser. You walk down an entrance hall to three doorways, one per era:

1. **Religious Era**: Antijudaism
2. **Racial-Nation Era**: Antisemitism
3. **Human-Rights Era**: Antizionism

Each era's gallery has wall text and framed works. Clicking a frame glides the camera to face it and shows its label.

## Running it

It's one static file, `index.html`. Open it in a browser or serve the folder with any static host (GitHub Pages: Settings → Pages → Deploy from branch → `main` / root). The 3D view loads Three.js 0.160 from jsDelivr; browsers without WebGL get a 2D fallback.

## Adding artworks

Artworks live in the `WORKS` array near the top of the script in `index.html`. Put each image in `art/` and add an entry with its title, artist, date, credit line and rights status. Frames show "Artwork to be chosen" until works are added.

The previous contents of this repository (the older exhibit patch files) are kept in the git history.
