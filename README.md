# Mesh releases / distribution

Role in Larry's edge-mesh pipeline (assigned 2026-12-22, old contents cleared by owner instruction):

- Distribution point for phone-installable artifacts: Acode mesh plugin zips, Pixel TPU node APK, setup sheets.
- Public on purpose: direct download links for the Pixel, no sign-in friction. No secrets, keys, or private code ever land here.
- Source of truth for code is the private main pipeline repo; this repo only carries built artifacts and install instructions.

## Current artifacts

- Acode mesh plugin: install via Acode Settings -> Plugins -> + -> LOCAL -> document -> plugin zip. Force-stop/reopen Acode if the panel banner is stale.
- Pixel TPU node APK: tap-install, allow notifications + battery-unrestricted, tap Download model in-app.

Artifacts are published here as they are verified on-device.
