# Architecture — VISUALIZER.5D-MultiVector

← [Wiki home](../README.md)

## What it is

A launcher place with **no tile**: `README.md` and this wiki. No `display.json`, no code.

## How the walker treats it

`walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) lists a folder when it holds an
entry marker (`index.html`, `Cargo.toml`, …), its own `display.json`, a placement in
`OS/system/pipeline.json`, or when an OS display names it as `launcher`
(`launcher_mirrors()`). None of those holds here, so it returns nothing and the Launch Pad shows no
tile. The screen it used to open is reached through the **3D Point Cloud** tile
(`VISUALIZER.3D-PointCloud`), whose manifest is generated from `PODS/POD.THIN/OS/Scanalyzer 3D/display.json`.

```
OS/Scanalyzer 3D/display.json  "launcher": "APK:Softapps/VISUALIZER/VISUALIZER.3D-PointCloud"
   └─ launcher_mirrors() ─▶ tile in VISUALIZER.3D-PointCloud ─ route #/scanalyzer-3d ─▶ OS window ─▶ Scanalyzer #/cloud
VISUALIZER.5D-MultiVector  (nothing names it) ─▶ no tile
```

## Inbound reference

No file reference: the Scanalyzer's `08_VISUALIZERS/` symlink was removed (`1dc4f43`); it lists this folder by portal path in its `SUITE/suite.json` (stage `08_VISUALIZERS`) and its `08_VISUALIZERS/README.md`.
