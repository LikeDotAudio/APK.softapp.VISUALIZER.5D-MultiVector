# VISUALIZER.5D-MultiVector delivery

Nothing is built here; the folder ships as two static files.

- **Repository:** https://github.com/LikeDotAudio/APK.softapp.VISUALIZER.5D-MultiVector, a submodule of APK.audio
  at `PODS/POD.THIN/Softapps/VISUALIZER/VISUALIZER.5D-MultiVector`.
- **Image:** `PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile` copies `PODS/POD.THIN/Softapps`
  (this folder included) to `/srv/www/Softapps`, linked as `/srv/www/APK:Softapps`; the
  Storage-Portal (:8080) proxies `/APK:Softapps/` to it.
- **The screen it names** is `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/` (`npm run build` = `tsc -b && vite build` in `Web_Front`).
  `dist/` is gitignored there, so the image carries it only when it was built in the checkout the
  image is built from; the Dockerfile copies sources, not builds.
- **After an edit here:** commit, bump the submodule pointer in APK.audio, and
  `up-stack.sh WEB.Frontend-Assets` (`PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh`) so the
  catalogue sees the new manifest.
- **Not automated:** building the Scanalyzer `dist/` before the image; any check that `app` still
  names a tab in `TAB_IDS`. No CI, no tests, no public site.
- **Smoke:** [SMOKE.md](../🧩Manual%20and%20Artifacts/SMOKE.md), written by `.apk.scripts/smoke.py`.
