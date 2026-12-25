# 🌌 5D MultiVector (`VISUALIZER.5D-MultiVector`) — retired tile

> **Type**: Softapp launcher place — this README and its wiki, no manifest and no code. **No Launch Pad tile.**
> **The screen it used to open**: the **3D Point Cloud** tile, [`VISUALIZER.3D-PointCloud`](../VISUALIZER.3D-PointCloud/README.md), generated from the OS display [`PODS/POD.THIN/OS/Scanalyzer 3D/display.json`](../../../OS/Scanalyzer%203D/display.json) (`#/cloud` of SCANALYZER.Like.audio).

Until 2026-10-30 this folder carried a `display.json` (`id` `Scanalyzer_5D`, `route` `#/scanalyzer-3d`) that put a second tile in the Launch Pad for the window `VISUALIZER.3D-PointCloud` already opens. There is no five-dimensional view anywhere in the Scanalyzer (`TAB_IDS` in `Web_Front/src/App.tsx` has no 5D tab and nothing computes a 5D manifold), so the tile was a second door to the same 3D point cloud. Two tiles for one screen is the duplication the OS-display `launcher` convention exists to stop (LOOSE-softapps-12-softapp-folders), so the manifest went in the 2026-10-30 audit remediation. With no `display.json`, no `launcher` naming it and no page, the walker (`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) lists nothing here.

The removed manifest also declared the topic `APK.audio/Gui/Display/Scanalyzer_5D`, which nothing published or subscribed to. The last commit with it is `8efb9bf`; the README of that era also listed `Arrays In` (`multi_dimensional_vectors`, `spectral_flux_arrays`, `timbre_clusters`), `Data Out`, `Data Channels` and a kurtosis/LUFS-manifold description — keys the manifest had already dropped and nothing in the tree ever read.

## Bring it back

If a real 5D view is built, give it its own OS display (`PODS/POD.THIN/OS/Scanalyzer 5D/display.json`) with `"launcher": "APK:Softapps/VISUALIZER/VISUALIZER.5D-MultiVector"` — the 3D-PointCloud / 4D-FaceBall pattern — and the tile comes back here, generated, with no manifest in this folder. Then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`).

The Scanalyzer's `08_VISUALIZERS/` hub used to symlink here; since SCANALYZER.Like.audio `1dc4f43` it lists this folder by portal path in its `SUITE/suite.json` (stage `08_VISUALIZERS`) and its `08_VISUALIZERS/README.md` — data, not a file link.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.5D-MultiVector.git` — a submodule of the monorepo.

**Documentation:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
