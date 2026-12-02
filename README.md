# Palette Book

A minimal, single-page site for collecting color palettes. Each collection is a row of editable color cards, and the collections are stored in `palettes.json` so they are kept in the project and tracked in Git.

## Features

- **Collections:** each collection is a named row of colors. The first one has five colors.
- **Editable cards:** click a swatch to open the color picker, or type a hex code (`#E76F51` or the short form `#E75`).
- **Any number of colors:** add a color with the `+` card at the end of a row, or remove one with the `×` that appears when you hover over a card.
- **Create collection:** choose how many colors the new collection starts with and click **+ Create collection**. It starts with random colors.
- **Rename and delete:** click a collection's name to rename it. Use **Delete** to remove the collection.

## Running it

The page loads `palettes.json` with `fetch`, and browsers block that when a page is opened straight from disk (`file://`). Serve the folder locally instead:

```sh
cd ~/Projects/palette-book
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Saving changes

Edits are kept as a draft in the browser's `localStorage` until you save, so a page refresh doesn't lose them. The header shows **Unsaved changes** while a draft exists.

- **Save to palettes.json:** in Chrome, Edge and other Chromium browsers, a save dialog opens. Select the project's `palettes.json` and overwrite it. Later saves in the same session write to that file without asking again. Other browsers download a `palettes.json` instead; move it into the project folder to replace the old one.
- **Revert:** discards the draft and reloads `palettes.json`.

After saving, commit the file to keep a history of your collections:

```sh
git add palettes.json
git commit -m "Update palettes"
```

## Data format

```json
{
  "collections": [
    {
      "name": "First Collection",
      "colors": ["#264653", "#2A9D8F", "#E9C46A", "#F4A261", "#E76F51"]
    }
  ]
}
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles and script, with no dependencies |
| `palettes.json` | Your color collections |
| `README.md` | This file |
