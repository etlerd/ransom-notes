# Ransom Note Game (working title)

A phone-based word-tile party game for The Short Coat Podcast. Each player gets a hand of word tiles on their phone, builds a "ransom note" answering a prompt, and submits it. Every submitted note is saved as a transparent 1920x1080 PNG plus a JSON file in a Google Drive folder, ready to drop into a Premiere Pro timeline. The host judges aloud on the show; there is no voting, no room codes and no host display screen.

Original words, prompts and design. Inspired by the ransom-note party game genre; not affiliated with any commercial game.

## How it works

```
Phones (index.html)  ──┐                           ┌── Google Drive folder "RansomNotes"
                       ├──>  Apps Script web app ──┤     R01_Ann_142233.png  (transparent, 1920x1080)
Host (host.html)     ──┘     (Code.gs, polling)    └──   R01_Ann_142233.json (words, order, fonts, positions)
        both hosted on GitHub Pages (static files)
```

- **Pages:** static HTML on GitHub Pages. No build step runs on the server; `build.py` runs on your computer.
- **Server:** one Google Apps Script web app. Holds the roster, the current round, the prompt deck, and writes files to Drive.
- **Updates:** phones and the host poll every 2.5 s (host: 2 s). Expect 1 to 3 s lag on round start and roster changes. The countdown uses server time, so all phones agree.
- **Rendering:** each phone draws the note on a canvas from the word list (not a screenshot), using seeded random styling (five Google fonts, scrap colors, rotation). Suffix and prefix tiles (`-s`, `-ing`, `un-`) attach to the neighboring word with no gap or hyphen.

## Game rules as built

| Item | Value |
|---|---|
| Players | up to 12 (`MAX_PLAYERS` in `Code.gs`) |
| Hand | 60 tiles per player per round, dealt from a deck of 874 unique words (1,019 tiles) |
| Hand minimums | 10 connectors, 14 nouns, 8 verbs, 8 describers, 4 endings (rest random) |
| Swaps | 3 per round, replaced from the same category |
| Note length | up to 40 tiles |
| Round length | host picks 60, 90, 120 or 150 s |
| Submission | Done button with confirmation, or automatic at zero if the note has at least one tile. One per player per round |
| Prompts | 100, picked randomly without repeats; used list survives New game; recycles when exhausted |
| Tabs | All, Nouns, Verbs, Describers, Connectors, Extras. Each has Random (reshuffles which words surface first) and A-Z, plus a search box |

Hands are generated from the player's token and the round number, so a refresh or a phone that went to sleep restores the same hand and note.

## Repository layout

```
build.py                 builds out/ and checks content
ransom_words.csv         word deck: word, pos, pos2, copies
src/prompts.txt          one prompt per line
src/Code.template.gs     server source (prompts inlined by build.py)
src/index.template.html  phone page source (deck inlined by build.py)
src/host.html            host page source
out/                     generated; deploy these
  Code.gs                paste into Apps Script
  index.html             upload to GitHub Pages
  host.html              upload to GitHub Pages
  prompts.txt            reference copy
```

`pos` is one of `connector`, `noun`, `verb`, `describer`, `extra`. `pos2` is an optional second part of speech; the word shows under both tabs. `copies` is how many identical tiles exist. Words starting or ending with a hyphen (`-s`, `un-`) are counted as endings for the hand minimums.

## Setup

1. **Server.** Create an Apps Script project and paste in `out/Code.gs`. Change the two passcodes at the top: `PASSCODE` (players) and `HOST_PASSCODE` (host only). Use plain letters and digits, and make them different. Run `setup()` once and approve permissions (creates the Drive folder `RansomNotes`). Deploy > New deployment > Web app, Execute as: Me, Who has access: Anyone. Copy the address ending in `/exec`.
2. **Pages.** Put `out/index.html` and `out/host.html` in the root of a public GitHub repository and enable GitHub Pages. Neither file contains a secret.
3. **Host.** Open `https://USER.github.io/REPO/host.html`. Enter the `/exec` address and both passcodes, Save and connect, then Copy player link. The link contains the `/exec` address and the player passcode, never the host passcode. Settings are stored in the host browser only.
4. **Players.** Open the link, type a name.

## Running a game

1. Players join; the roster appears on the host page.
2. Pick a length, Start round. The prompt and timer show large on the host page (use it as the on-screen display if you like).
3. Players build notes and press Done, or time runs out and notes auto-submit.
4. Files appear in the Drive folder as `R<round>_<Name>_<HHmmss>.png` and `.json`. Syncing that folder to the editing computer is the intended Premiere workflow.
5. Start the next round. Phones reset their hand, note and swaps automatically.

Host controls: **End round now**, **New game** (clears players; they must retype names; keeps used prompts), **Reset used prompts**, and **x** next to a player to remove them (their phone returns to the join screen).

## Output files

PNG: transparent background, 1920x1080, notes centered and scaled to fit.

JSON:

```json
{
  "app": "ransom-notes", "version": 1,
  "round": 1, "prompt": "...", "player": "Ann",
  "submittedAt": "2026-10-21T21:42:33.000Z", "auto": false,
  "canvas": { "w": 1920, "h": 1080 }, "seed": 123456789, "scale": 1,
  "fontsLoaded": { "Special Elite": true, "...": true },
  "words": [ { "word": "never", "label": "never", "font": "Special Elite", "size": 86,
               "rotation": -0.03, "scrap": "#fff3b0", "x": 640, "y": 410, "w": 260, "h": 120 } ]
}
```

The per-tile positions allow re-rendering the note elsewhere (for example an animated Remotion version). If `fontsLoaded` shows a `false`, that phone drew the note with a fallback font.

## Customizing

Edit `ransom_words.csv` or `src/prompts.txt`, then:

```
python3 build.py
```

`build.py` fails on duplicate prompts, prompts over 110 characters, bad part-of-speech values and duplicate words. Redeploy `out/Code.gs` (Deploy > Manage deployments > pencil > New version) when prompts change, and re-upload `out/index.html` when words change. Set `WORDS_CSV=/path/to/file.csv` if the CSV is not in the parent folder of `build.py`.

Tunable constants: `Code.template.gs` (`MAX_PLAYERS`, `FOLDER_NAME`), `index.template.html` (`HAND_SIZE`, `MINS`, `SWAPS_PER_ROUND`, `MAX_NOTE`, `POLL_MS`).

## Redeploying after a change

Saving the Apps Script file does not update the live address. Always Deploy > Manage deployments > pencil icon > Version: New version > Deploy. The `/exec` address stays the same.

`resetAll()` in the Apps Script editor wipes players, round and used prompts. Saved state from an older version of the script is discarded automatically.

## Troubleshooting

The host page shows a red error line under the prompt, and the phone page shows it in a banner at the top. Apps Script answers every request with a redirect (HTTP 302) before the real reply (200); that is normal.

| Message | Cause |
|---|---|
| `bad passcode` | Passcode in the page settings differs from the one in `Code.gs`, or `Code.gs` still has the `change-me-...` placeholders |
| `bad host passcode` | Host passcode mismatch (affects only Start, End, New game, Reset, Kick) |
| `unknown action` | Old version of the script is still deployed; create a New version |
| `Run setup() once...` | `setup()` has not been run in the current project |
| `name taken` | Another phone already joined with that name (case-insensitive) |
| `game full` | 12 players already joined |
| `wrong round` / `not in this game` | Upload arrived after a new round started, or the player was removed |
| Phone shows "Link needed" | Opened without the player link; use the link from the host page |
| Upload failed on a phone | Tap Retry upload, or Save image and send it to the host |

## Privacy and security

- Passcodes are a shared-secret gate, not accounts. Anyone with the player link can join and upload to your Drive folder while the web app is deployed. Redeploy with new passcodes to cut off old links.
- Files are saved under your Google account in a private folder. Nothing is public.
- The repository can be public: it contains no passcodes or web app address.

## Testing status

Automated: hand dealing (500 simulated players), swaps, join, duplicate names, rounds, auto-submit, uploads, kick, new game and prompt reset, using one simulated host and three simulated phones against a stand-in for the Apps Script server. Rendering and the phone layout were checked in headless Chromium. Verified live on a real Apps Script deployment: polling, host controls and phone join. Not yet verified live: Drive uploads from many phones at once, and the five Google fonts on all devices.

## Known limits

- Polling, not push: 1 to 3 s lag. Apps Script free accounts have daily request and runtime quotas; a 12-player session polling every 2.5 s is well inside them for a one-hour show.
- Players are identified by name plus a token stored in the phone's browser. Clearing site data means rejoining under a new name.
- Single game at a time; no accounts, scoring or voting.
