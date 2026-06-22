# AGENTS.md — The Billionaire Dark Arts Card Game

## Project overview

Single-file vanilla SPA: HTML + inline CSS + inline JS. No framework, no build tools, no dependencies. Open `index.html` directly in a browser.

## Repo layout (non-obvious)

```
THE_BILLIONAIRE_DARK_ARTS_CARD_GAME/
├── README.md                        # Game rules + embedded index.html source
└── THE_BILLIONARE_DARK_ARTS_CARD_GAME/   # Git repo (note: "BILLIONARE" typo)
    ├── .git/
    └── README.md                    # Copy of parent README (with embedded index.html)
```

- **The `index.html` file does NOT exist standalone.** The source is embedded at the bottom of the inner `README.md` (starting around line 193). If you need to extract or deploy it, copy the HTML block from that README.
- Git remote: `git@github.com:Chenboda01/THE_BILLIONARE_DARK_ARTS_CARD_GAME.git`
- One commit: `53d7cb0 Initial commit`

## How to run

Just open `index.html` in any browser. No server needed. The game persists scoreboard data to `localStorage` under key `bda-players`.

## Architecture

### State management
- **Scoreboard**: `players` array persisted to `localStorage('bda-players')`. Each player: `{ name, wins, losses, billionaire }`.
- **Game engine**: Mutable global `gameState` object on `window`. Never serialized — lives only for the current game session.

### Game engine data structures

`gameState` shape:
```js
{
  players: [{ name, hand, eliminated, phoenixUsed, unforgivableCount, stunned, bleeding, transmogged, obliviated }],
  deck: [{ suit, suitName, suitSymbol, tier, power, defense, rank, rankValue, rankSymbol }],
  discardPile: [],
  currentPlayer: Number,
  turnPhase: 'draw' | 'play',
  log: [],
  winner: null | player,
  destroyedSuits: []
}
```

### Suit integer IDs (magic numbers used in `switch(card.suit)`)

| ID | Suit | Tier |
|----|------|------|
| 1 | Gold | Wealth |
| 2 | Diamond | Wealth |
| 3 | Rocket | Wealth |
| 4 | Yacht | Wealth |
| 5 | Crown | Wealth |
| 6 | Lightning | Mythic |
| 7 | Phoenix | Mythic |
| 8 | Dragon | Mythic |
| 9 | Latent Core | Mythic |
| 10 | Stupefy | Combat |
| 11 | Avada Kedavra | Unforgivable |
| 12 | Crucio | Unforgivable |
| 13 | Imperio | Unforgivable |
| 14 | Sectumsempra | Combat |
| 15 | Fiendfyre | Combat |
| 16 | Entrail-Expelling | Horror |
| 17 | Molly's Disintegration | Horror |
| 18 | Dolohov's Curse | Combat |
| 19 | Transmogrification | Horror |
| 20 | Obliviate | Horror |

### i18n

Translations stored in global `L` object keyed by locale (`en`, `zh`, `es`, `fr`, `de`, `ja`, `ko`). Access via `T(key)` — falls back to English if key missing in current locale. Current locale in `currentLang` variable, persisted to `localStorage('bda-lang')`.

### Navigation

Tab-based SPA. Current tab persisted to `localStorage('bda-tab')`. Tabs: `rules`, `deck`, `ranks`, `combos`, `tiers`, `tips`, `play`, `scoreboard`, `about`. Content rendered by `renderContent(tabId)`.

## Known gaps (rules vs. implementation)

These win conditions and mechanics appear in the README rules but are **not implemented** in the game engine:

- **Collection Victory** (collect one card from all 20 suits) — no detection logic
- **Unforgivable Trinity** (win using all 3 Unforgivable Curses before Azkaban) — no detection logic
- **Duel mechanic** (highest rank wins, winner takes loser's card, JOKER wild) — `playCard()` has no duel resolution branch
- **Latent Core copy** — logs "Copies any power" but does not actually copy anything
- **Imperio control** — logs "Controls next turn" but does not actually take control
- **Molly's Disintegration** suit targeting — pushes `card.suitName` to `destroyedSuits` but never checks `destroyedSuits` when playing cards
- **Crown discard 2** — only discards 1 card (`for i=0;i<2` but `t.hand.pop()` called twice on same player — second call works)

## CSS conventions

- CSS custom properties in `:root` (dark theme, gold accent `#ffd700`)
- BEM-like naming: `.info-card`, `.suit-card`, `.player-hand`, `.game-card`, `.nav-btn`
- State modifiers: `.active`, `.selected`, `.warning`, `.success`
- One media query at `max-width: 768px` for mobile
- Buttons use `.btn` base with variant classes: `.btn-win`, `.btn-lose`, `.btn-billionaire`, `.btn-delete`, `.btn-reset`

## When adding features

- Keep everything in a single `index.html`. Do not split into separate JS/CSS/HTML files unless explicitly requested.
- New i18n keys must be added to ALL 7 languages in the `L` object (en, zh, es, fr, de, ja, ko).
- Card suit IDs are magic numbers 1-20 in the switch/case of `playCard()`. If adding a suit, append at the end (ID 21+).
- If adding a targetable card, add its suit ID to the `needsTarget` array in `selectCard()` (currently: `[4,5,10,11,12,14,16,18,19,20]`).
- Game engine functions operate on the mutable global `gameState`. New functions should follow the same pattern — no immutability or state lifting needed.
- Scoreboard persists to `localStorage`; game state does not (session-only).
