# Glaze Lab

A working notebook for one cone 5–6 glaze shelf: what's on it, what's missing, which layering combinations are worth firing, and what actually happened when they were.

**Live page:** https://linzi-create.github.io/glaze-lab/

## What's here

| File | What it is |
|---|---|
| `index.html` | The app. Reads `glaze-data.json` at load. Pure client-side, no build step. |
| `glaze-data.json` | The data: glaze shelf, test tiles and results, likes, logged ideas, questions, style profile. |
| `photos/` | Test-tile photos. Reference one by filename from a tile and it shows up on the page. |

## How to use it

Open the page, work in it — add a glaze, log a test-tile result, like a combination. Changes are held in your browser.

To make them permanent, go to the **数据 / Data** tab, press **Download glaze-data.json**, and replace the file at the repo root:

```bash
git add glaze-data.json && git commit -m "update shelf data" && git push
```

GitHub Pages rebuilds within a minute. Git history becomes the version record — every data change gets a readable diff.

## Photos

Drop an image into `photos/`, commit it, then open the tile in the app, press **加照片 / Add photo** and type the filename. Download and commit the JSON as above.

## The recommendation engine

The Combinations tab isn't a fixed list — it scores every possible pairing on the shelf against a few rules: a stable base under a flowing top, shino over a dark ground, a clear underneath as an activator, value contrast. Combinations you like push similar pairings up the ranking. Add a glaze and everything recomputes.

## Firing context

Cone 5–6, fired by an outside service that accepts runny glazes. Atmosphere unconfirmed but assumed to be electric oxidation. Runny glazes go on a cookie with the top layer kept to the upper third.

Manufacturers do not publish colourant chemistry for these glazes — nothing here should be read as a claim about rutile, iron or cobalt content. Food-safety notes carry the manufacturer's own wording, or say "unconfirmed".
