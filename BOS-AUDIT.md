# BOS audit — Facebook (2026-12-25, v0.29.1 candidate)

- Base: upstream SysAdminDoc/HushFacebook v0.29.0 (86bb097), Facebook
  591.1.0.61.56 (589.0.0.103.55 still supported), Facebook Lite
  543.0.0.6.108, Morphe Manager 2.12.0 or newer. 142 patches.
- BOS deltas are exactly the ones in the working v0.28.0 build
  (upstream 740b714 + BOS commits): bos-release workflow
  (--dependency-verification off), MORPHE-SOURCE.md, and Save crash
  file to Downloads (SAVE_CRASH_FILE) off by default with its test.
  Release metadata only besides that: version 0.29.1,
  patches-bundle.json pointing at this fork without the upstream
  public_key, patches-list.json version, and this file.
- NOT carried over from v0.28.2/v0.28.3: fail-open launch guards,
  privacy-default pass, and the five in-app privacy switches
  defaulted on (hold analytics uploads, hold camera-roll processing,
  hold motion sensors, don't send reel watch history, don't save
  search history). They stay upstream-off; turn them on in the app
  once it opens. No BOS branding, no Liquid Glass.
- Anti-tracker patches keep upstream default-on, same as v0.28.0:
  Block ad telemetry, Disable Audience Network, Hold back analytics
  uploads, Hide read receipts. Install beside Meta's apps and
  Restore screens on re-signed builds also stay upstream default-on.
- Upstream delta audit (740b714 -> v0.29.0, 386 commits): 103 files
  added (Java/Kotlin only, no .so/.dex/.apk/.jar/.aar), 980 modified,
  none deleted. All AndroidManifest.xml files byte-identical, so no
  new permissions. Added main-source files scanned: no token,
  clipboard, location, device-ID, contacts/SMS, exec or dynamic code
  loading; the only new host is facebook.com / m.facebook.com for the
  opt-in signed-out WebView page (Missing replies on the web, off by
  default), plus license-header github.com links. LiteVideo only
  checks WRITE_EXTERNAL_STORAGE before saving a Lite video.
  Settings: 28 switches added (27 off by default; AI posts on feed
  on, preserving the existing feed behaviour), no existing default
  changed, none removed. Dependencies: morphe-patcher 2.9.0 ->
  2.9.1, manager floor 2.11.0 -> 2.12.0, ARSCLib test pin updated.
- Honest limit: Facebook itself still talks to Meta servers and its
  SDK classes remain in the APK; patches block ad telemetry,
  Audience Network and analytics uploads, they do not make Facebook
  private from Meta.
- Not device-tested. Facebook launch on the Find X9 Pro is test
  priority 1 for BOS bundle candidate 1.0.43-candidate1; prod stays
  on the pinned v0.28.0 until that passes.

## v0.30.1 (2026-12-30)

Upstream HushFacebook v0.30.0 merged clean (audit: no new hosts, permissions,
trackers or data collection; Facebook targets unchanged 591.1.0.61.56 /
589.0.0.103.55, Lite retargeted, Morphe Manager 2.13.0+). BOS deltas kept:
Save crash file to Downloads off by default; new Text and splash colors patch
set default off (visual, unconfirmed). GmsCore support stays default off; its
MicroG option defaults to Morphe MicroG 8 (app.morphe.android.gms, c2dm
permission app.morphe.android.c2dm), matching MicroG-RE 8.0.1. Anti-tracker
patches keep upstream default-on. Not device-tested.
