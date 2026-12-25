# 5D MultiVector manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This repository is a retired tile. It has no program and no screen. The view that it opened is the **3D Point Cloud** tile.

## Before you start

- You do not need to install anything.

## The screen

There is no screen. The picture shows the files in the repository and the removed display file.

![Output of `git ls-files` and `git show 8efb9bf:display.json`](../%F0%9F%93%B8Shots/retired-manifest.png)

## What to use instead

1. Open the operating system shell.
2. Open the Launch Pad.
3. Press the **3D Point Cloud** tile.

See the 3D Point Cloud manual for the operation.

## Bring the tile back

Do this only when a real five-dimensional view exists.

1. Make an operating system display file `PODS/POD.THIN/OS/Scanalyzer 5D/display.json`.
2. Set its `launcher` to `APK:Softapps/VISUALIZER/VISUALIZER.5D-MultiVector`.
3. Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`.

Do not copy a `display.json` into this folder.

## Troubleshooting

| Problem | Cause | Action |
| --- | --- | --- |
| No 5D tile in the Launch Pad | The tile is retired | Use the 3D Point Cloud tile |
| An old link to `Scanalyzer_5D` fails | The display id was removed | Change the link to `Scanalyzer_3D` |

## Limits

- No program in the repository computes five dimensions.
