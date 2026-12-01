# Battle Bard

A Magic: The Gathering **Commander** life counter that plays each player's theme music through **Spotify** on a shared speaker (a Google Home) when their turn starts, with shared background music in between. Hosted on **GitHub Pages**; used on a tablet or phone lying in the middle of the table.

## Shape of the project

- **One page, no build step.** Everything is in `index.html`: markup, a `<style>` block, a `<script>` block. No framework, no bundler, no npm.
- `assets/` holds media the page loads by relative path: `musicians.webp` (title-card painting, transparent background), `grit-light.webp` / `grit-dark.webp` (grunge textures laid over the whole title card by `.bbhero::after` with `screen` and `::before` with `multiply`; greyscale, made from the source photos), `light-leak.jpg` (colour light leak, its own `.bbleak` layer, `screen` at 30%), `keep-awake.mp4` (silent loop used to stop the screen sleeping where the Wake Lock API is missing), `brand/` (source logo).
- Deploy = commit and push; GitHub Pages serves the repo root. Keep every path relative so it works both at `127.0.0.1` and on Pages.

## Running it locally

```
python -m http.server 8000 --bind 127.0.0.1
```
Open **http://127.0.0.1:8000/** (not `localhost`: Spotify rejects `localhost` redirect URIs). Spotify login needs `http://127.0.0.1:8000/` listed under Redirect URIs in the Spotify developer dashboard, next to the GitHub Pages URL. The page uses `location.origin + location.pathname` as its redirect URI.

`localStorage` is per address, so the local copy starts empty. Use Players & commanders → Backup to move data between the live site and local.

## External services

- **Spotify Web API**, PKCE flow in the `SP` object (client ID entered by the user in setup; no secret). Scopes: playback state/modify, playlist-read-private/collaborative. Development-mode app, Premium required. Endpoints used: `/me`, `/me/player`, `/me/player/play|pause|next|repeat|volume`, `/me/player/devices`, `/me/playlists`, `/search`.
- **Scryfall API** via `scry(path)`: commander/art search (`/cards/search` with `unique=art`, `is:commander`), `/cards/named`, plus an index of reskinned cards (`is:flavorname or set:om1`, Secret Lair / Universes Beyond names) cached weekly in `bm.flav`.

## State (all in localStorage, prefix `bm.`)

| key | object in code | what |
|---|---|---|
| `bm.settings` | `S` | music rules, layout (`face`/`ends` for 4 or 6/`head` for 5; `face` with 6 goes three down each long side in portrait), player count, saved card rotations |
| `bm.lib` | `lib` | commander catalogue keyed by slug: name, colours, default art, `pk`/`pw` partner kind |
| `bm.profiles` | `profiles` | saved players: name, art, theme, `decks` (saved commanders/pairs), `cmdrs[key]` per-player commander music/art/reskin name |
| `bm.pod2` | `pod` | setup seats: `rows[i] = {pid, cmdr, cmdr2, p2}` |
| `bm.game` | `game` | live game: players (life, poison, `cd` commander damage keyed by attacker seat `"j"`/`"jb"`), active, clock, `themes` already played |
| `bm.tok` / `bm.pkce` | `SP.tok` | Spotify tokens |
| `bm.pos` | `positions` | resume positions per theme key |

Units: a single commander is keyed by its slug; a partner pair by `pairKey(a,b)` = sorted `"a+b"`, with ONE theme and ONE art (`unitView`, `unitSet`, `themeUnit`, `artUnit`).

## Key functions (search for these)

- Board: `buildBoard`, `updateBoard`, `updateTile(i)`, `updateHub`, `seatPlacement` / `endsPlacement` / `headPlacement` / `sidesPlacement`, `drawOrn` (frame lines + name labels in the gutters), `setArrange` (rotate/swap mode), `swapSeats`, `renderLayBar`, `layoutOpts` (layouts per player count), `renderLaySeg` / `layIcon` (setup layout menu, icons drawn from `seatPlacement`).
- Damage: `renderTray`, `toggleTray`, `trayAct`, `markWinner`, `winnerIdx`.
- Music: `desired()` decides what should play (commander/pair theme → player theme → background; themes once per game unless `S.themeEvery`; `M.replay` for tap-to-replay), `sync()` makes Spotify match, `skipSong`, `restartSting`, `victoryTheme` (when `markWinner` sees a new winner, their commander theme, else player theme, plays as a whole song).
- Library/search: `csAttach` (Scryfall art dropdown), `flavIdx`, `libFromCard`, `recordDeck`, `quickDecks`, `openProfiles` (Players / Commanders / Backup tabs), `partnerKind` / `canPartner`.
- Misc: `askNewGame` / `openNewGameSetup`, `keepAwake` / `releaseAwake`, `undo` (snapshots via `push()`).

## Design system

- Colour tokens on `:root` (29, keep it small; no new hex without a reason):
  - brand `--pink` / `--on-pink`, and `--go` (neon green, Spotify-connected dot only);
  - `--table` (black: the ground and every dark ink) and `--cream` (every light ink); there are no other inks;
  - the dark M3 roles `--md-sys-color-*` from `#ED176D` (`primary` aliases `--pink`); use the role names directly, there are no short aliases;
  - signals `--poison`, `--danger`, `--danger-fill`, `--gold`; mana pips `--W` … `--C` (built at runtime as `var(--${k})`).
- `.pp` (paper panels, dialogs) recomputes every M3 role from its `--f` field and `--k` ink, so two tokens with the same `:root` value are not interchangeable: check `.pp` before merging. Paper dialogs (`#mod.pp`) have an arched top; only the main Menu (`.orn`, added in `openMenu`, cleared by `openModal`) uses the player card shape: 30px corner scoops via `mask`, and a double frame with corner sparks drawn as a 9-slice SVG `border-image` (generated by a script; the ink in it is `#0b0a09`, so it assumes the cream field). A mask clips box-shadow, so the Menu has none.
- Each player card's accents use the seat colour (`SEATC`, CSS var `--pc`); card fields come from `FIELD` with `--table` ink (`--cream` on black).
- Title card ornament (`.bbframe` SVG, 805×700 stage units, plus the `.bborn` crosshair grid) borrows the board's shapes: the card ticket outline with 30px corner scoops, the four-point spark at frame corners, the label plate with a diamond. Poster touches: pills, corner arrows, micro-text, ruler ticks, pink chamfered tabs. Keep it cream at low opacity with pink as the only accent.
- Fonts: Instrument Sans (UI, condensed width 75 for big numbers/headings), Germania One sparingly. Title card uses the Battle Bard SVG logo, with worn edges from the `#bbwear` SVG filter (noise displacement; `scale` sets how rough).
- Spacing scale: every padding, margin and gap is `var(--space-4|8|16|24|32|48|64)` (or 0), defined on `:root`. No in-between values; where a space must clear something, add steps (setup clears the start bar with `--space-64` + `--space-48`).
- Rule for nested rounded shapes: inner radius = outer radius − padding (paper panel 32 − 24 = 8; chip tab 17 + 8 = 25).
- Cards adapt with **container queries** (`@container`) at widths 460/340/300 and height 200; check phone portrait, phone landscape and tablet when changing card layout.

## Known debt / conventions

- The stylesheet is one pass, grouped by section: tokens, base, setup page, title card, new game bar, paper panels, controls, pod seats, dialogs, dialog contents, card search dropdown, toast, game board, player card, life total, chip tab, turn tab, damage tray, rotate and swap seats, hub, keyframes. Each selector is defined once (container/media variants sit at the end of their section). Add or change a rule in its section instead of appending overrides at the end. Order still matters between rules of equal specificity, so keep a state rule (`:hover`, `.active`, …) after the rule it overrides.
- Functions are not wrapped after definition any more: extend the function itself.
- Player names and commanders on the board are drawn as labels in the gutters (`drawOrn`, `.olab`; a label too short for name + commander scrolls, `ornScroll`); the `.who` block inside each card is screen-reader text only. Commander damage shows on the chips (`.tag.cd`, `near`/`hot`), not as a ring on the card.
- Never write user data outside `bm.*` keys; keep backups (`exportBackup`/`importBackup`) in sync with any new stored fields.
