# Frequenz Gridpool Library Release Notes

## Summary

<!-- Here goes a general summary of what this release is about -->

## Upgrading

<!-- Here goes notes on how to upgrade from previous versions, including deprecations and what they should be replaced with -->

- `AssetsConfig.rated_bounds(at=...)` counts assets under a market location only if its relation to the microgrid applies at `at`. It returns zero bounds instead of `None` if a type has assets but none counts at `at`. `at` is now optional: leave it out to sum all assets.

## New Features

<!-- Here goes the main new features and examples or instructions on how to use them -->

- `AssetsConfig.assets()` takes an optional `at`: only assets installed at that instant then count, and those under a market location only if its relation to the microgrid applies.

## Bug Fixes

<!-- Here goes notable bug fixes that are worth a special mention or explanation -->
