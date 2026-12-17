# BOS audit — Facebook (2026-12-17, restore v0.28.3)

- Base: upstream SysAdminDoc/HushFacebook main 740b714 (2026-12-16),
  newer than upstream release v0.28.0.
- v0.28.3 restores upstream code and defaults after patched Facebook
  closed on launch on Find X9 Pro: BOS fail-open launch guards and
  the privacy-default pass are removed. "Install beside Meta's apps"
  and "Restore screens on re-signed builds" are back to upstream
  default-on. Liquid Glass stays removed; do not re-add without a
  device test.
- Only remaining code diff vs upstream: anti-tracker in-app switches
  default ON (hold analytics uploads, hold camera-roll processing,
  hold motion sensors, don't send reel watch history, don't save
  search history) and Save crash file to Downloads default OFF.
  Tracker patches Block ad telemetry, Disable Audience Network and
  Hold back analytics uploads are upstream default-on.
- Extension audit: no analytics SDK, no advertising ID / ANDROID_ID /
  device ID collection, no exec/dynamic code loading in main code.
  Network in extension is user-initiated only: media downloads,
  clipboard-link resolving, and the release check to api.github.com
  (CHECK_FOR_RELEASES default OFF).
- Honest limit: Facebook itself still talks to Meta servers and its
  SDK classes remain in the APK (scanner will list them); patches
  block ad telemetry/Audience Network/analytics uploads, they do
  not make Facebook private from Meta.
