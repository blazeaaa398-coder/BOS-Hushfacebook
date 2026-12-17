# BOS audit — Facebook (2026-12-17)

- Base: upstream SysAdminDoc/HushFacebook main 740b714 (2026-12-16),
  newer than upstream release v0.28.0. Fork diff vs upstream is only
  BOS privacy defaults, fail-open launch guards, release workflow and
  bundle metadata. No BOS feature code added to Facebook.
- Liquid Glass tab bar (Prophet1218) removed from BOS All Patches
  2026-12-17: Facebook closed on launch with it on Find X9 Pro.
  Facebook stays as upstream HushFacebook. Do not re-add glass
  without a device test.
- Extension network audit: no HttpURLConnection/OkHttp/Socket, no
  analytics SDK, no advertising ID / ANDROID_ID collection in patch
  extension code. Only URL is a github.com issue link opened by user
  tap in Report a problem.
- Tracker/privacy patches ON by default: Block ad telemetry,
  Disable Audience Network, Hold back analytics uploads, Hide read
  receipts. In-app defaults: hold analytics uploads, hold camera-roll
  processing, hold motion sensors, appear offline, hide read
  receipts, hide chat typing — all ON. Save crash file to Downloads
  OFF. GmsCore support, Install beside Meta's apps, Clone, Disable
  Play Store updates — opt-in only.
- Honest limit: Facebook itself still talks to Meta servers and its
  SDK classes remain in the APK (scanner will list them); patches
  block ad telemetry/Audience Network/analytics uploads, they do
  not make Facebook private from Meta.
