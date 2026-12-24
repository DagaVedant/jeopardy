# Jeopardy template cleanup - spec

Status: implemented.

## Goal

Make the single-page Jeopardy game reusable as a template. A host can upload one `.zip` (a `game.json` plus images) and play, or put `game.json` and images next to `index.html` in the repo. The built-in Thanksgiving game stays as the fallback sample. The look and flow of the game itself does not change.

## Agreed decisions

| Topic | Decision |
| --- | --- |
| Reuse modes | Both: files in the repo next to `index.html`, and runtime `.zip` upload in the browser |
| UI changes | Game visuals stay identical. Small controls in the current style are allowed |
| Built-in content | Keep the current Thanksgiving/India questions as the built-in sample; remove Wikipedia photo loading and missing `images/*.jpg` references |
| JSON format | New clean, readable format. Old `{D, teams}` exports are still accepted |
| Image matching | Clue `image` is a path relative to the JSON (e.g. `images/eiffel.jpg`). ZIP mirrors those paths. Fallback: unique filename match |
| ZIP upload entry | Start screen only: a small link under "click to start" |
| Swap game later | Editor's Import button accepts `.json` or `.zip` |
| Precedence | Saved browser game > repo `game.json` > built-in game |
| Persistence | IndexedDB for the active game, its scores and image blobs |
| Old saved data | Migrate the old localStorage game once, then delete the old entry |
| Editor export | Downloads one `.zip` with `game.json` + images. No base64 in JSON |
| Images | Keep originals as-is (PNG, GIF, SVG, transparency preserved). No JPEG resize |
| Editor scope | Add/remove rounds and a Final Jeopardy image |
| Clue without image | Show nothing; no placeholder box or "search:" line |
| Teams | Optional in JSON; 4 generic teams when omitted |
| ZIP support | Browser built-ins and a small inline writer. No libraries, works offline |
| Import and scores | Importing a game in the editor starts it fresh (scores 0, tiles reset) |
| Repo files | `index.html`, `game.json`, `README.md` |

## Clean JSON format

```json
{
  "title": "Thanksgiving Jeopardy!",
  "teams": [
    { "name": "Team Chai", "color": "#e53935" }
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

Field rules:

- `title`: optional string. Default `Jeopardy!`.
- `teams`: optional array of 1 to 8 `{name, color}`. Default: `Team 1` to `Team 4` with the first four palette colors. `color` is a CSS color; the editor uses hex.
- `rounds`: required, non-empty array. Each round has `name` (default `Round N`) and `categories` (at least one).
- Category: `name` string, `clues` array (may be empty).
- Clue: `value` number (default 0), `clue` and `answer` strings, optional `hint` string, optional `dailyDouble` boolean (default false), optional `image` path.
- `final`: required object with `category`, `clue`, `answer` strings and optional `image`.
- Empty or whitespace `image` means no image.
- Any number of rounds, categories and clue rows works. Short categories are padded with used tiles as today.
- Unknown keys are ignored. All text renders through `textContent` as today.

### Old format acceptance

`{D: {title, rounds: [{name, cats: [{name, clues: [{v, q, a, hint, dd, img}]}]}], final: {cat, q, a}}, teams}` is accepted wherever a game JSON is parsed (ZIP, repo, editor Import):

- Map `rounds -> rounds`, `cats -> categories`, `v -> value`, `q -> clue`, `a -> answer`, `dd -> dailyDouble`, `img -> image`.
- Drop `search`, `wiki`, `file`.
- Inline data-URL `img` values become media blobs stored as `images/photo-01.<ext>`, numbered per game, and the clue points at that path.
- `teams` is kept if present.

## ZIP format

### Reading

- `game.json` must sit at the ZIP root. Otherwise fail with a clear toast.
- Image entries use the same relative path as in the JSON, with forward slashes. Reject absolute paths and `..` segments.
- If an exact path is missing, and exactly one entry in the ZIP has that basename, use it. Otherwise the image is missing.
- Ignore directory entries, `__MACOSX/` and `.DS_Store`.
- Use `DecompressionStream('deflate-raw')` for method 8 entries and copy method 0 (stored) entries directly.
- Encrypted archives, ZIP64, other compression methods, more than 2000 entries, or more than 500 MB uncompressed total fail with a clear toast.
- `game.json` is decoded as UTF-8 and normalized. Invalid JSON or a missing `rounds`/`final` fails with a toast that states the reason. The current game stays active on any failure.

### Writing (editor Export)

- One `.zip` named after the game, containing `game.json` (2-space pretty JSON with `image` paths only) and every image the draft references, at those same paths.
- Writer uses stored entries (no compression) with correct CRC32 and central directory. `shortcut: no deflate on export, images are already compressed; upgrade if zip size becomes a problem`.
- ZIP paths come from the media map keys.

## Images

- Every image is stored as an original `Blob` (bytes + MIME type) in IndexedDB. No resize, no re-encode. PNG transparency, GIF animation and SVG stay intact.
- In-memory model: a `Media` map of `path -> Blob`. Display uses object URLs created from blobs; revoke old URLs when the active game or draft is replaced.
- Editor photo upload, clue-screen photo button, paste and drop add the original file as `images/<sanitized original name>`. Collisions get `-2`, `-3`, ... A pasted image with no name uses `images/paste.png` or the matching extension for its MIME type.
- Repo images are fetched from the relative path and stored as blobs on load.
- Missing image files: one toast lists missing paths (first 5 then "and N more"). The game still loads and those clues play without a picture.
- Only references in the media map are ever loaded into `img.src`. JSON never supplies arbitrary URLs.

## Storage (IndexedDB)

- Database `jeopardy`, version 1.
- Object store `state`: key `active` holds `{ game: <clean JSON>, state: <score/board state> }`.
- Object store `media`: key = image path, value = Blob.
- Every save replaces the active game and the referenced media in one read-write transaction, so a failed save leaves the previous game intact.
- Only the active game is kept. Unreferenced media is dropped on save.
- On quota or write failure: toast `storage full. use Edit > Export .zip to back up`, and keep the game running in memory.
- If IndexedDB cannot be opened: run from memory for the session, show one toast, do not delete old localStorage data.
- Scoring state keeps today's shape: `teams[{name, score, color}]`, `used{}`, `turn`, `round`, `started`, `lastAmt`, `finalDone`.

### One-time migration

On boot, if no `active` record exists and localStorage has `thanksgivingJeopardy.v2`:

1. Normalize `D` to the clean format, including base64 `img` to media blobs.
2. Keep `G` (teams, scores, used, turn, round, started, lastAmt, finalDone) as is. `used` keys are index-based and still match.
3. Write active record + media in one transaction.
4. Only after that succeeds, remove the localStorage key.

## Boot order

1. Open IndexedDB.
2. Migrate legacy localStorage game if needed.
3. If `active` exists: restore it and resume as today (no splash when `started` is true).
4. Else fetch `game.json` relative to `index.html` (`cache: 'no-store'`).
   - Found and valid: normalize, fetch referenced images, save to IndexedDB, start a fresh game.
   - Not found or not fetchable (including `file://`): silently use the built-in sample.
   - Found but invalid: toast the reason, then use the built-in game.
5. Else: built-in sample, fresh game.

## UI and flow

### Game screens (unchanged look and behavior)

- Splash, board, clue overlay, Daily Double wager flow, timer, hint, photo/paste/drop/remove photo, show answer, Final Jeopardy, winner screen, score editing, team turn, New game, Fullscreen: same styling, fonts, colors, animations and labels unless listed below.
- Static page title becomes `Jeopardy`; the game title still replaces it at render.
- No-image clues render no `.noimg` box and no search text. The `.noimg` style and code are removed.
- Final Jeopardy shows `final.image` (existing `.cimg` style) on the clue stage and the answer stage. Stage 0 (category and wagers) shows no image.

### Start screen

- Under `click to start`, add a small link-style button: `Upload a game (.zip)`. Same `.sp2` look, clickable, `stopPropagation` so it does not start the game.
- Shown only on the initial start splash, not on round-transition or Final splashes.
- Opens a hidden `<input type="file" accept=".zip,application/zip">`. No drag-drop for ZIP.
- On success: store the imported game, show the new title on the splash with the same `click to start` + upload link, and start fresh on click.
- On failure: toast the error, stay on the splash.

### Header

- Remove `Load photos`. Remaining buttons: previous arrow, round name, next, Edit, New game, Fullscreen.

### Editor

- Remove the `photo search term` column and its header label. Grid columns drop from 8 to 7: value, clue, answer, hint, DD, photo, delete.
- Photo column: same thumb + add/change + x behavior, now backed by the draft media map and original blobs.
- Buttons: `Export JSON` becomes `Export .zip`; `Import JSON` becomes `Import .json / .zip`. Same styles and positions.
- Round tabs get `+ add round` and `remove round` (`.btn small`). `remove round` is hidden or disabled when only one round exists. A new round is `Round N` with one `New Category` holding 5 blank clues at 200, 400, 600, 800, 1000.
- Final Jeopardy section gets a photo picker (thumb, add/change, x).
- Draft is `{game, teams, media, fresh}`. Opening Edit clones the active game, state teams and media. Cancel throws the draft away.
- Import (`.json` or `.zip`): replaces draft game, teams and media. Works for clean and old formats. Marks the draft fresh. Nothing applies until Save & close; toast says so as today.
- Reset to default questions: loads repo `game.json` (if fetchable) or the built-in sample into draft game + media; editor teams stay as they are; marks the draft fresh.
- Save & close:
  - Fresh draft (after Import or Reset): new game state with draft teams at score 0, `used {}`, `turn 0`, `round 0`, `lastAmt 100`, `finalDone false`, `started true`; board renders immediately.
  - Normal draft: keep scores by team index and keep `used` as today; clamp `turn` and `round`.
  - Save active game + referenced media in one transaction, then close and toast `saved`.

### Clue screen photo actions

- Photo button, paste and drop write the original blob to the active media map and save the active game.
- Remove photo clears the clue's `image` reference and saves.

## Repo files

- `index.html`: one self-contained file with embedded fonts, no third-party code, no build step. Network use limited to repo `game.json` and its images.
- `game.json`: current Thanksgiving questions in the clean format, including the four built-in teams, hints, Daily Double flags and Final. No images. Same content as the built-in fallback.
- `README.md` (brief): what it is; upload a `.zip` to play; repo mode (`game.json` + images folder next to `index.html`, served over http(s)); JSON field reference; ZIP layout; image and storage notes; browser support for ZIP (Chrome/Edge 80+, Firefox 113+, Safari 16.4+); note that browser edits and uploads stay in that browser only.

## Cleanup removals

Remove the Wikipedia photo loader, the auto photo load on startup, `WIKI`, `FILES`, the `C()` helper, `images/*.jpg` defaults, `fileToDataUrl` JPEG re-encode, the `.noimg` placeholder, the localStorage read/write path (keep the key only for migration), and the `Load photos` button.

## Browser support and errors

- ZIP read/write needs `DecompressionStream`. On a browser without it, ZIP upload shows: `this browser cannot read .zip files. update your browser or use a game.json in the repo.` Everything else keeps working.
- Clear toast messages for: not a zip, no `game.json` at root, invalid JSON, invalid structure, unsupported zip feature, storage full, unreadable file.

## Out of scope

- No visual redesign, font, color, layout or animation changes to the game screens.
- No multiple images per clue, audio, or video.
- No ZIP drag-drop, no cloud sync, no accounts, no share links.
- No editor changes beyond those listed above.
- No starter `.zip` file in the repo.
- No compression in exported ZIPs; no encrypted or ZIP64 archives.

## Deliberate shortcuts

- Export ZIP entries are stored, not deflated. Upgrade if exported zips get too large.
- ZIP CRC is verified on write, not on read (browser decompression does not expose it). Upgrade if corrupted archives matter.
- One active game per browser. No game library. Upgrade if hosts need several games at once.
- IndexedDB storage limits follow the browser; large image sets can still hit quota and show the storage toast.

## Acceptance checks

1. Fresh browser, no `game.json`: built-in Thanksgiving game starts. No Wikipedia or missing-image requests. No `Load photos` button. Only a favicon 404 at most.
2. Repo mode: with `game.json` + `images/` next to `index.html`, fresh browser loads that game and its images. Missing image is listed in a toast and the clue has no picture box.
3. ZIP upload from the start screen: `game.json` at root + `images/*`; game plays with images; reload resumes scores, cleared tiles and images; cleared tiles stay clear.
4. Bad zips (no root `game.json`, bad JSON, non-zip file) leave the current game untouched and show a toast.
5. Editor Export `.zip` re-uploads cleanly; exported `game.json` has relative paths and no base64.
6. Editor: add/remove round, Final image, change/remove photo, Save and Cancel; Import of old export, new JSON and `.zip` resets scores and tiles on Save; plain edits keep scores.
7. Old localStorage game migrates: questions, scores, cleared tiles and photos survive; old key removed.
8. Saved browser game wins over a newly added repo `game.json`. Draw board, widths, colors and animations unchanged from today.
9. PNG transparency and GIF animation survive upload/export round trips.
