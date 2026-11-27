# Patch notes

Target build: **Hollow Knight PS4, CUSA13285, version 01.02**.

The offsets below are specific to this build and the GoldHEN configuration in this repository. Do not assume they apply to another game version or Title ID.

## Infinite Jump

- **GoldHEN offset:** `0x7FF838C9`
- **RVA:** `0xE78C9`
- **Original bytes:** `74 23`
- **Patched bytes:** `90 90` (two NOP instructions)

The original conditional jump (`JE +0x23`) is replaced with NOPs. This removes the conditional branch that blocks the aerial-jump path when the relevant player-data flag is disabled.

The interpretation of the nearby `PlayerData` field at offset `+0xAF4` as `infiniteAirJump` was inferred from its proximity to the `isInvincible` field at `+0xAF3`; that field mapping was not independently confirmed from a complete field table.

## True Invincibility

- **GoldHEN offset:** `0x7FF7BED0`
- **RVA:** `0xDFED0`
- **Original first byte:** `55` (`push rbp`)
- **Patched byte:** `C3` (`ret`)

The patch replaces the function prologue byte with an immediate return in `HeroController.TakeDamage`. This bypasses the normal damage handler.

In console testing, saws and spikes no longer caused damage/death. This does not prove that every environmental death path or kill boundary is handled by this function.

## Retained entries

The JSON also includes **Inf HP** and **Max Geos**, retained from an existing cheat set and credited to Saso. They are included for convenience and are not presented as newly reverse-engineered patches in this project.

## Address terminology

- **RVA (Relative Virtual Address):** an address relative to the loaded image base.
- **GoldHEN offset:** the address format used by the cheat configuration for this target.
- **File offset:** a byte position in a file; it is not interchangeable with an RVA or a runtime address.

The address relationship was derived for this specific build by comparing the mapped code with known official cheat hooks. Treat it as build-specific rather than a universal conversion rule.
