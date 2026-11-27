# Hollow Knight — PS4 GoldHEN Cheats

GoldHEN cheats and runtime memory patches for **Hollow Knight PS4**.

## Latest release

**v1.0.0** — initial public release. See [CHANGELOG.md](CHANGELOG.md) for details.

## Compatibility

- **Title ID:** `CUSA13285`
- **Game version:** `01.02`
- **Process:** `eboot.bin`
- **Test environment:** PS4 with GoldHEN 2.4b18.12

These patches target this specific game build. Offsets are not universal across versions or Title IDs.

## Included cheats

| Cheat | Description |
|---|---|
| Inf HP | Retained entry from the existing cheat set |
| Max Geos | Retained entry from the existing cheat set |
| Infinite Jump | Removes the conditional branch that blocks repeated aerial jumps |
| True Invincibility | Returns early from `HeroController.TakeDamage` |

## Installation

1. Copy `cheats/CUSA13285_01.02.json` to:
   `/user/data/GoldHEN/cheats/json/CUSA13285_01.02.json`
2. Start Hollow Knight.
3. Open the GoldHEN cheat menu and enable the desired cheats.

Back up your save before experimenting. These are runtime memory patches: they do not add checkpoints or modify the game's save system.

## Testing

The new invincibility patch was tested in-game: saws and spikes no longer caused damage/death during the test. Not every environmental hazard, kill boundary, or out-of-map state has been exhaustively tested. Infinite Jump can make it possible to move around after falling outside the intended play area; this may cause unusual states or softlocks.

## Repository layout

- `cheats/CUSA13285_01.02.json` — GoldHEN cheat configuration
- `docs/patches.md` — patch addresses and byte changes
- `docs/research-notes.md` — reverse-engineering notes and caveats

## Credits

- **Saso** — attribution retained for the existing Inf HP and Max Geos entries.
- **Quattro** — Infinite Jump and True Invincibility patches, reverse-engineering, integration, and console testing.

Please preserve the original attribution for the retained entries. Their provenance should be checked against the original release before redistributing them independently.

## Disclaimer

Unofficial fan-made project. Not affiliated with Team Cherry or Sony. No game executable or copyrighted game assets are included.
