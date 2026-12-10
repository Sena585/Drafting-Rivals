# Draft Rivals V9.3

Read the existing `index.html` before making changes. Use it as the starting point and preserve all existing game features and behavior when developing updates.

## Features to preserve

- All 72 collectible units and the EXR, SSR, SR, R, and LEXR rarities.
- Gems, coins, and missions.
- Customizable decks of five units.
- A maximum unit level of 7.
- Three-round drafting and the existing best-of-three match flow.
- AI battles and private online 1v1. Award the online match winner 20 gems and 1,000 coins.
- Battle speeds of 1x, 2x, and 3x.
- Password-protected local profiles.
- Save import and export.
- Free-to-play progression without real-money purchases.

## Player progress and save compatibility

- Never reset existing player progress when updating the game. Keep historical local 1v1 wins in existing saves and count them toward lifetime trophies and migrated win missions. Preserve local profiles, unlocked units, unit levels, decks, currencies, mission progress and claims, and match history and counters stored by the game.
- Preserve the existing browser storage keys and support existing exported saves. If the save structure changes, migrate older data without losing progress and validate the migrated data before replacing the original.
- Test updates with an existing saved profile and a fresh profile. Verify that existing players can still unlock their profiles, retain progress after a reload, and import and export saves.

## Testing and publishing

- Test new features and the existing features they affect. Fix bugs found during testing before publishing and retest the fixes.
- Keep approved updates compatible with the existing GitHub Pages website. Preserve the existing site URL, static hosting setup, and `index.html` entry point. Verify asset and navigation paths in the existing GitHub Pages deployment layout when they change.
- Publish only approved updates.
