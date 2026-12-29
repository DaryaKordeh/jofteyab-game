# JoftYab

JoftYab is a small memory game for kids: flip cards, find matching pairs, and work your way through twelve levels. The whole game is in Persian and laid out right to left, and even the numbers are shown with Persian digits. The name means "pair finder".

The project is just two files, one for the page and its logic, one for the look. No install, no build step, no JavaScript libraries.

## Running it

Open `jofteyab.html` in a browser. `style.css` needs to sit next to it, since that is the path the HTML links to. No server is needed. Vazirmatn is loaded from Google Fonts in the HTML; without internet the game still works and the font falls back to Tahoma or Segoe UI. If you want it fully offline, download Vazirmatn, put it next to the files, and define it with `@font-face` instead of the Google Fonts link.

There are no automated tests; opening the page in a browser is how you try it. Progress is stored with `localStorage`, so in private mode or when the browser blocks storage, the game works but does not save.

## The files

**`jofteyab.html`** has three screens, `home`, `map`, and `game`, plus a full-screen overlay (`#overlay`) for end-of-level messages. The page starts with `lang="fa"` and `dir="rtl"`. Screens are switched by the `active` class and the `showScreen` function. All the game logic lives in the `<script>` at the bottom of the file: the shape and level definitions, SVG drawing, sound, and star scoring. Card shapes are inline SVG, and the game has no image files.

**`style.css`** handles the look. The main colours are defined in `:root`. Buttons sit on an offset shadow and press down on `:active`. Cards flip with `perspective` and `rotateY`. At 480 pixels and below a few values shrink. There are `:focus-visible` outlines for buttons and cards, and `prefers-reduced-motion` turns off all animations and transitions.

## How it plays

On the home screen, three sample cards sit above the title; the first and the third flip on their own to show what the game is about. They are decorative and not clickable. Below them are three age buttons: 3 to 5, 6 to 8, and 9 to 12. Picking a group unlocks the first level of that group (levels 1, 5, and 9) unless later levels were already unlocked, then takes you to the map. The age is not stored; only those unlocked levels stay.

The map has three rows, one per age group, each with four levels. Unlocked levels show their stars, and the rest show a padlock. Finishing a level unlocks the next one.

The small rules:

- Cards are revealed in pairs. The first one alone does not count as a move; the second one does.
- A correct pair turns green after half a second and stays face up. A wrong pair stays visible for 1.3 seconds in the first four levels and 0.9 seconds after that, then flips back.
- The move limit is checked after a wrong pair. If your last allowed move is a correct pair, the game does not end right there.
- Timers exist only in levels 7 to 12 and count down from that level's value. When 10 seconds or fewer are left, the timer chip turns red.
- Stars depend only on moves, not on time. Each level has a good threshold of `pairs × 1.6`, or `pairs × 2.2` in the first four levels. At or below that you get three stars, up to 1.6 times that you get two, and more than that gives one. The map keeps only the best star count for each level.

After all pairs are found, a congratulation panel appears with stars and confetti falling from the top. On the last level, the next-level button gives way to a message that the game is finished. If time or moves run out, a loss panel appears with retry and map buttons.

Sounds are not files: `playSound` creates a few short notes with Web Audio, one for flipping a card, two for a correct pair, one for a wrong pair, and several for a win or a loss. The sound button is on the home screen and the map, and its label changes as it toggles, but the setting is not saved across reloads.

Progress is saved in `localStorage` under the key `jofteyab`:

```json
{ "unlocked": 5, "stars": { "1": 3, "2": 2, "3": 1, "4": 3 } }
```

`unlocked` is the highest unlocked level, and `stars` holds each level's stars under numeric keys. The level in progress, the chosen age group, and the sound setting are not stored. To wipe progress, run `localStorage.removeItem("jofteyab")` in the browser console or clear the site data.

## If you want to change things

Levels live in the `levels` array, and each item's index is its level number minus one. `buildMap` draws four buttons for each group in `groups`; adding a 13th level means either adding a new age group with a matching `start` or changing the map loop. The age button icons are built in `buildHome` from `symbols[i * 3 + k]`; if you go past three groups, that part needs adjusting too.

Each `symbols` entry has a `shape` and a `color`, and `drawShape` draws the shape. To add one, add a new branch to `drawShape` and a new entry to `symbols`. The number of pairs cannot exceed the number of `symbols` entries. Matching relies on the index in `symbols` (`data-symbol`), so two entries that look alike will not match each other; every shape and colour combination must be unique. An unknown `shape` leaves a blank white card. Levels 1 to 4 take symbols from the start of the array, and from level 5 on the set is chosen randomly from the whole array, so the order of `symbols` matters for the easy levels.

For difficulty, `pairs` and `cols` control the layout, `moves` and `time` set the limits (0 means none), and the star formula is in `finishWin`. The comparison delays are hard-coded in `flipCard`.

Some colours are hard-coded in JavaScript rather than coming from `:root`: the group colours, shape colours, sample card colours, and confetti colours. Text is split between the HTML and the JavaScript functions; if you add text with numbers, use `toFa` so they stay in Persian digits. The font comes from the Google link in `<head>`.

## Things worth knowing

- Saved data belongs to that browser on that device; switching browsers or clearing data starts you over.
- The `setTimeout` timers for card comparisons are never cancelled. If you hit restart or map while two cards are still being compared, the old timer can fire against the new board. Also, if the timer runs out in the middle of a comparison, the result of a correct pair can arrive after the loss message and cover it. A later version could hold these timer ids and clear them in `startLevel` and `goToMap`.
- The end-of-level panel is not a dialog, does not trap focus, and does not close on Escape. Card labels are just "card" and do not tell a screen reader whether a card is face up or matched. If accessibility matters, those are the first places to look.
- There is no licence file next to the project; settle that before publishing it anywhere.
