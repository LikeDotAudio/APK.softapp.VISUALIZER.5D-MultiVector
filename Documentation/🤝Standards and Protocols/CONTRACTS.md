# VISUALIZER.5D-MultiVector contracts

This repository holds no code and keeps no live contract.

## The walker rule

`walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270`) lists a folder when it holds an entry marker, its own `display.json`, a placement in `OS/system/pipeline.json`, or when an OS display names it as `launcher` (`launcher_mirrors()`, `:235`). None holds here, so the Launch Pad shows no tile.

## Retired

| Item | Value | Last kept at |
| --- | --- | --- |
| Display id | `Scanalyzer_5D` | commit `8efb9bf`, `display.json` |
| Topic | `APK.audio/Gui/Display/Scanalyzer_5D` (nothing published or subscribed) | same |

## To restore

A display under `PODS/POD.THIN/OS/` with `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.5D-MultiVector"`.

## Listing by path

SCANALYZER.Like.audio names this folder by portal path in `SUITE/suite.json` (stage `08_VISUALIZERS`), as this repository's README records.

## Audit coverage

Read: `README.md` and this page (the repository has no source, config or script file); `walk_project()` and `launcher_mirrors()` cited parts of `apps.py`. Not read: the other `Documentation/` pages, the screenshots and SCANALYZER's `suite.json`.
