# ZyrexCore website guide

The site uses a small shared system. You should not need to edit five different pages when adding portfolio work.

## Where to edit things

| What you want to change | File |
|---|---|
| Add, remove or rename games, GFX and 3D projects | `portfolio-manifest.json` |
| Homepage game status / update notes | `update-notes.js` |
| Add or replace the featured YouTube video | `assets/js/site.js`, function `audio()` |
| Shared colours, spacing, cards and responsive layout | `assets/css/site.css` |
| Navigation, rendering, search, theme and interactions | `assets/js/site.js` |
| Homepage content and page headings | The matching root HTML file |

## Add a portfolio item

Open `portfolio-manifest.json`. Add one object inside the top-level array. Keep commas between objects and use one of these `type` values:

- `game` for a Roblox experience
- `gfx` for graphic design
- `model` for a 3D asset

### Game example

```json
{
  "type": "game",
  "number": 4,
  "title": "My New Roblox Game",
  "url": "https://www.roblox.com/games/123456789/My-Game",
  "description": "A short description of the experience.",
  "thumbnails": [
    "https://tr.rbxcdn.com/your-thumbnail-url"
  ]
}
```

### GFX or 3D example

Upload the image into the matching folder in `assets`, then reference its path:

```json
{
  "type": "gfx",
  "number": 23,
  "title": "Poster Design",
  "file": "GFX/Poster Design.jpg"
}
```

For a model, use `"type": "model"` and a path such as `"Models/Chair.png"`.

**Important:** JSON is strict. Use double quotes, do not leave a comma after the final object, and make sure the image filename matches exactly.

## Update the homepage status card

Edit the `GAME_UPDATE_NOTES` object near the top of `update-notes.js`.

- `visible: true/false` controls whether the card appears.
- `noUpdates: true/false` changes the card between the no-update state and a normal update.
- `gameName`, `updateName`, `subtitle`, `image` and `playUrl` control its content.
- Add as many strings as needed to the `notes` array.

## Design and layout

The shared design lives in `assets/css/site.css`. Start with the `:root` variables to change the colour palette. All pages load the same stylesheet and JavaScript, so shared changes apply across the site.

The root HTML pages are intentionally small. They provide page-specific headings and containers; the shared app fills the project cards and navigation.

## Publish

The live site is deployed by GitHub Pages from the repository's `main` branch. Commit changes to `main`; allow a short time for Pages to publish them.
