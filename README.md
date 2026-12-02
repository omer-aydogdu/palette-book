# Palette Book

A minimal, single-page site for collecting color palettes and font pairings. It has two tabs, **Colors** and **Typography**, and everything is stored in `palettes.json` so it is kept in the project and tracked in Git.

## Features

### Colors

- **Collections:** each collection is a named row of colors. The first one has five colors.
- **Editable cards:** click a swatch to open the color picker, or type a hex code (`#E76F51` or the short form `#E75`).
- **Any number of colors:** add a color with the `+` card at the end of a row, or remove one with the `×` that appears when you hover over a card.
- **Create collection:** choose how many colors the new collection starts with and click **+ Create collection**. It starts with random colors.
- **Rename and delete:** click a collection's name to rename it. Use **Delete** to remove the collection.

### Typography

- **Font pairs:** each pair shows a sample header and paragraph in its two fonts.
- **Names:** click a pair's name to rename it. New pairs are named Font Pair 01, Font Pair 02 and so on.
- **Change fonts:** use the **Header** and **Body copy** dropdowns to the right of the sample. The list has system fonts and a set of free Google Fonts, grouped into sans-serif, serif and monospace.
- **Add and delete:** **+ Add font pair** adds a new pair below the others, and **Delete pair** removes one.

Google Fonts are loaded from `fonts.googleapis.com` the first time a pair uses them, so they need an internet connection. System fonts work offline.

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

After saving, commit the file to keep a history of your collections and font pairs:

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
  ],
  "typography": [
    {
      "name": "Font Pair 01",
      "heading": "Georgia",
      "body": "System Sans"
    }
  ]
}
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles and script, with no build step |
| `palettes.json` | Your color collections and font pairs |
| `README.md` | This file |
