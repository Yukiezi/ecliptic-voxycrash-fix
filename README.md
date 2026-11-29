# Ecliptic Seasons × Voxy 0.2.19-beta crash patch

This repository is initially empty. It contains a source patch for the crash in Ecliptic Seasons: Fabricated 26.2 / 0.15.5.1 when its Voxy tint table is rebuilt after a seasonal change.

## Root cause (verified against supplied jars)

Ecliptic Seasons iterates `ModelFactory.modelsRequiringBiomeColours` and unconditionally casts each element to `me.cortex.voxy.common.util.Pair`. Voxy 0.2.19-beta also stores entries as `ModelFactory$ModelBlockStatePair`, a record with accessors `model()` and `state()`. The blind cast causes the reported `ClassCastException` during `rebuildTintTable`.

## Fix

Normalize the entries before tint-table iteration:

- retain entries already represented by `Pair<Integer, BlockState>`;
- for Voxy's `ModelBlockStatePair`, use a Mixin accessor to read `model` and `state`, then wrap them in the expected `Pair`;
- log and skip any unknown entry type rather than crashing the client.

The patch keeps the tint-table refresh path active; it does not disable Voxy or seasonal foliage/tint integration.

## Files

- `patches/ecliptic-seasons-voxy-0.2.19-beta.patch` — source patch and accessor/config additions.
- `VERIFICATION.md` — the three independent checks performed before preparing the patch.

## Apply/build

This is a source patch for the Ecliptic Seasons: Fabricated source tree, not a standalone Fabric mod. Apply it to the matching 26.2 source, then build Ecliptic Seasons with that project's Gradle wrapper. The supplied Ecliptic Seasons jar is proprietary/ARR and is not redistributed here.

No compiled replacement jar is included: the source project and its Gradle build environment were not available in this empty patch repository, and this patch must be built against the exact matching Ecliptic Seasons source/dependencies.
