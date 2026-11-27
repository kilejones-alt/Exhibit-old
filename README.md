# The Third Era

**Antizionism and the History of Jew-Hatred.** A STOP AZ digital exhibition.

A walk-through gallery in the browser. You walk down an entrance hall to three doorways, one per era:

1. **Religious Era**: Antijudaism
2. **Racial-Nation Era**: Antisemitism
3. **Human-Rights Era**: Antizionism

Each era's gallery holds works made by people who lived through the events, with wall text and museum labels. Clicking a work moves you up to it and shows its label.

## Structure

- `index.html`: the whole site (walk, eras, artwork pages, about).
- `art/`: the exhibited works.
- `walk/`: pre-rendered walkthrough film frames (WebP, desktop and phone sizes) with clickable hotspots. Any gallery without frames falls back to the live 3D walk (Three.js 0.160 from jsDelivr).

Serve the folder with any static host. GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
