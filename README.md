# Jeopardy template

A single-file Jeopardy party game for a host and a screen. `index.html` holds the board, the clue screen, the scoreboard, the editor and a built-in Thanksgiving sample game. There is no build step and no dependency.

There are two ways to use it:

- **Upload a ZIP in the browser.** Open the page and pick `Upload a game (.zip)` under `click to start` on the start screen. Choose a ZIP with your `game.json` and images. The game starts fresh and stays saved in that browser.
- **Put files next to `index.html`.** Add `game.json` and an `images/` folder to the same folder as `index.html`, then serve it over http(s). A browser with no saved game loads it on the first visit.

The page picks the game in this order: a game saved in the browser, then `game.json` next to `index.html`, then the built-in sample.

## ZIP layout

Put `game.json` at the root of the ZIP, not in a subfolder. Put images at the same relative paths the JSON names:

```
game.zip
  game.json
  images/
    eiffel.jpg
    final.png
```

- If an exact path is missing, the app tries a unique file with the same name anywhere in the ZIP.
- Folder entries, `__MACOSX/` entries and `.DS_Store` files are ignored.
- Stored and standard deflate ZIPs work. Encrypted and ZIP64 archives do not.
- If an image is missing, a toast lists it. The game still loads and that clue plays without a picture.

## Repo mode

1. Put `index.html`, `game.json` and your `images/` folder in one site folder.
2. Serve the folder over http(s), for example `python3 -m http.server`, or upload it to any static host.

To change the game later, use the editor: `Import .json / .zip` loads another game and `Export .zip` downloads the current one. Files on the server are not changed by the editor.

## JSON format

```json
{
  "title": "Thanksgiving Jeopardy!",
  "teams": [
    { "name": "Team Chai", "color": "#e53935" },
    { "name": "Team Coffee", "color": "#43a047" }
  ],
  "rounds": [
    {
      "name": "Jeopardy!",
      "categories": [
        {
          "name": "Name That Place",
          "clues": [
            {
              "value": 200,
              "clue": "The Eiffel Tower (France)",
              "answer": "The Eiffel Tower",
              "hint": "iron tower in paris",
              "dailyDouble": false,
              "image": "images/eiffel.jpg"
            }
          ]
        }
      ]
    }
  ],
  "final": {
    "category": "Made in India",
    "clue": "This strategy game began in India ...",
    "answer": "What is chess?",
    "image": "images/final.jpg"
  }
}
```

Fields:

- `title`: optional. Default `Jeopardy!`.
- `teams`: optional, 1 to 8 items with `name` and `color` (a CSS color; the editor uses hex). If omitted, the game starts with Team 1 to Team 4.
- `rounds`: required, at least one. `name` is optional (default `Round N`). Each round needs at least one category.
- `rounds[].categories[].name`: category title.
- `rounds[].categories[].clues[]`: `value` (number, default 0), `clue`, `answer`, optional `hint`, optional `dailyDouble` (true opens the Daily Double wager), optional `image` (path relative to `game.json`).
- `final`: required. `category`, `clue`, `answer` and optional `image`.

Any number of rounds, categories and clue rows works. A category with fewer clues than others gets used tiles in the empty cells. A clue without an image, or with an empty `image`, shows no picture. Unknown keys are ignored. An invalid file shows a toast with the reason and leaves the current game alone.

Old `{D, teams}` exports from the earlier version still load wherever a game JSON is accepted, including ZIP upload, repo mode and the editor.

## Images

- Original files are kept as they are. PNG transparency, GIF animation and SVG stay intact.
- Images are stored as blobs in IndexedDB, not inside `game.json`.
- Photos added in the editor, or with the photo button, paste or drop on a clue screen, use the original file.
- A browser keeps only the active game, with its scores and photos.

## Saving and export

- `Save & close` in the editor saves the game to this browser only. It does not change files in the repo.
- `Export .zip` downloads a ZIP with `game.json` plus every image the game uses. It is ready to upload again. The JSON holds image paths, not image data.
- `Import .json / .zip` in the editor replaces the questions, teams and images. `Save & close` applies it and starts that game fresh: scores go to 0 and all tiles come back.
- `Reset to default questions` loads the repo `game.json` (when present) or the built-in sample into the editor. Your editor teams stay as they are.
- `New game` keeps the questions, photos and teams, and resets scores and tiles.
- Uploads, edits and scores stay in that browser. Another browser or device starts from the repo game or the built-in sample.

Old saved games from the earlier version (stored in localStorage) move to IndexedDB by themselves on the first load, including their photos.

## Browser notes

- Loading a ZIP (upload or editor import) needs a current browser: Chrome or Edge 80+, Firefox 113+, or Safari 16.4+. Older browsers show an error when loading a ZIP; Export .zip, JSON import and repo mode keep working.
- The page works offline, including from `file://`. Repo mode is the exception: `game.json` and its images need http(s) hosting.
- Storage room depends on the browser. If it fills up, a toast tells you to use `Export .zip` to back up.
- ZIP upload is on the start screen only. To swap the game later, use `Import .json / .zip` in the editor.
