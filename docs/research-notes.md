# Reverse-engineering notes

## Target

- Game: Hollow Knight (PS4)
- Title ID: `CUSA13285`
- Version: `01.02`
- Runtime cheat loader: GoldHEN 2.4b18.12

## Files examined

The analysis used the game's native executable and IL2CPP-related files:

- `eboot.bin`
- `Il2CppUserAssemblies.prx`
- `global-metadata.dat`

The metadata was identified as IL2CPP metadata version 24. The managed C# gameplay code is compiled to native code, while metadata preserves names and structural information useful for mapping methods and types.

## High-level workflow

1. Inspect IL2CPP metadata to identify relevant types and methods.
2. Map metadata method information to native function pointers.
3. Compare the mapping against known official cheat hooks as a sanity check.
4. Inspect the native control flow around the gameplay behavior.
5. Choose a minimal patch, recording both original and replacement bytes.
6. Test the resulting GoldHEN configuration on the actual console.

## Relevant code paths

### Infinite Jump

The analysis identified `HeroController.LookForQueueInput` as relevant to queued jump input and located a conditional branch in the aerial-jump path.

The patch changes the two-byte conditional branch at RVA `0xE78C9` from `74 23` to `90 90`.

The association of `PlayerData+0xAF4` with `infiniteAirJump` was inferred from nearby field layout, not conclusively established from a complete field mapping. The runtime behavior was tested on the target console.

### True Invincibility

The patch targets `HeroController.TakeDamage` at RVA `0xDFED0`, replacing its first byte (`55`) with `C3` (`ret`).

This makes the handler return immediately. Console testing confirmed that saws and spikes did not cause damage/death in the tested situations. Not all hazard, void, respawn, or kill-boundary paths were traced or tested exhaustively.

## Important caveats

- All offsets are specific to CUSA13285 version 01.02.
- The relationship between the native image layout and GoldHEN offsets was inferred by matching known hooks for this build; do not generalize it to other builds.
- A patch that bypasses a damage handler can also bypass side effects expected by the game. Falling outside the map or entering unusual states may cause softlocks.
- The reverse-engineering notes describe the analysis process and its confidence limits; they are not a complete formal proof of every code path.

## Suggested foundations for reproducing the work

- C and C++ fundamentals
- x86-64 assembly and calling conventions
- ELF and executable image layouts
- Ghidra or IDA Free for disassembly and control-flow analysis
- IL2CPP metadata structure and tools such as Il2CppDumper
- Careful byte-level comparison and repeatable testing on the target hardware
