# VISUALIZER.5D-MultiVector principles

VISUALIZER.5D-MultiVector holds no code. It is a manifest (`display.json`) naming one screen of the Scanalyzer web app
— nothing of its own: there is no 5D screen, and the `route` `#/scanalyzer-3d` opens the Scanalyzer 3D window (`#/cloud`), the same 3D point cloud `VISUALIZER.3D-PointCloud` names — and filing it under `Softapps/VISUALIZER/`. Ecosystem rules are in the monorepo's
`Documentation/🏛Philosophy/` (*Soft Apps*); this page names what this folder keeps.

## The rules it keeps

1. **One build, many windows.** The screen is written once, in
   `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/components/CloudTab/CloudTab.tsx`; this folder points at it with a deep link
   (`?solo=1#/cloud`), chosen by `tabFromHash()` (`Web_Front/src/App.tsx:40`) from `TAB_IDS`
   (`:38`). Nothing is copied.
2. **The shell owns navigation.** With `?solo=1` the app hides its own header and tab strip and asks
   the shell to open another screen by `postMessage({ apkos: 'scanalyzer', … })`
   (`Web_Front/src/soloWindow.ts:41`), answered by
   `PODS/POD.THIN/OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`.
3. **A manifest, not a module.** This repository declares where the screen is; the code lives in
   exactly one place.
4. **Soft front, no hardware.** The screen reads analysis records and plays audio through the app's
   shared `<audio>` element; it writes to no device and no bus topic.

## Where it breaks them

- **A pointer, not a window.** The manifest carries `route` `#/scanalyzer-3d` (PLAN-3415.01) and no page, so the Launch Pad lists the folder and `OS.launchApp`
  (`PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js`) opens `PODS/POD.THIN/OS/Scanalyzer 3D/display.json`, the window that frames
  `?solo=1#/cloud`. The folder only keeps the entry where people look for it.
- **`arraysIn`, `dataOut`, `dataChannels` are read by nothing.** They are descriptive;
  `apkos/scanalyzer/handoff` is a `postMessage`, not an MQTT topic.
- **The repository is named for a visualization that does not exist.** `TAB_IDS` (`Web_Front/src/App.tsx:38`) has no 5D tab and nothing computes a 5D manifold. The manifest says so — `name` "MultiVector (opens the 3D Point Cloud)", and the `description` ends "There is no separate five-dimensional view" — and its `route` opens the 3D window; only the folder and repository names still say 5D.
