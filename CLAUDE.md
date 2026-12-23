# Notes for Claude

A stand-alone resource, separate from the argument-mapping-book textbook, and the sequel to disappearing-diamonds. Owner: Dona (philosophy professor, not a programmer).

- Everything is in `index.html`; there is no build step. GitHub Pages publishes `main`, so a push to `main` goes live. Show Dona changes before pushing them.
- Each page of the story is a `<section>`: `data-map` is its map, `data-show` what is on it so far, `data-bad` what has a red X, `data-light` what is lit when the page opens, and `data-ask` which questions the story has taught by then. The maps are in `MAPS` in the script. A So-What objection (`side: 1`) is drawn beside the claim it is about.
- The wording is Dona's. Flag changes; don't make them silently. She approved the corrections to her Word file on Dec 23, 2026. "No better than that of a 2-year-old child" was pointed out to her and left as she wrote it.
- Keep Simon Cullen's MIT notice at the top of `index.html`.
- Checks: axe (WCAG 2.2 AA) in light and dark, every page at desktop, tablet and phone width, no sideways scrolling. On phones, axe can report target-size for a letter partly under the bottom bar; scroll and test again. Not done yet: Silktide, and a trial with someone who uses a screen reader.
