# Ecliptic Seasons × Voxy 0.2.19-beta crash patch

Source-level compatibility patch for Ecliptic Seasons: Fabricated 26.2 / 0.15.5.1 and Voxy 0.2.19-beta. The patch addresses the seasonal tint-table rebuild crash without disabling Voxy or seasonal foliage/tint integration.

## Root cause

The supplied Ecliptic Seasons jar's Voxy tint-table rebuild blindly casts model entries to `me.cortex.voxy.common.util.Pair`. Voxy 0.2.19-beta can store entries as `ModelFactory$ModelBlockStatePair`, which exposes `model()` and `state()`. That mismatch produces the reported `ClassCastException`.

## Patch files

- [PATCH.md](PATCH.md) — source changes to add the Mixin accessor, register it, and normalize model entries before tint-table rebuild.
- [VERIFICATION.md](VERIFICATION.md) — three independent checks performed before build consideration, plus build status.

## Important

This repository is a source patch/documentation repository, not a standalone Fabric mod. Apply the patch to the matching Ecliptic Seasons 26.2 source checkout and build using that project's Gradle wrapper. No compiled replacement jar is included or claimed; the matching Gradle project and build environment were not present in this repository.
