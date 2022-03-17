# What’s new in Firefox Reality v1.2.2

* Greatly improved Vimeo 360° video support.
* Draft multiview GL extensions support.
* Fixes for image quality on WebVR sites that request high levels of sharpness.
* Improvements to the Chinese Pinyin keyboard
* Enabled fixed-foveated rendering on WaveVR platform devices.
* Various UI improvements to the non-headset ("NoAPI") build.
* Enable 72hz display rate in Oculus Go.
* Performance enhancements and bug fixes.

# Commits

* [`acbd7af`](/mozillareality/firefoxreality/commit/acbd7af) Bump FxR version to 1.2.2.
* [`3c896ff`](/mozillareality/firefoxreality/commit/3c896ff) support video playback on Vimeo 360 video pages via WebCompat Web Extension (fixes issue #841) [`#1238`](/mozillareality/firefoxreality/pull/1238)
* [`2fe2fd2`](/mozillareality/firefoxreality/commit/2fe2fd2) Adjust controller beam position and orientation to closer match the system's (fixes #1291) [`#1301`](/mozillareality/firefoxreality/pull/1301)
* [`67bc471`](/mozillareality/firefoxreality/commit/67bc471) Replaced the AC Telemetry scheduler [`#1300`](/mozillareality/firefoxreality/pull/1300)
* [`d51276d`](/mozillareality/firefoxreality/commit/d51276d) Bump GV version. Fix WebVR texture sharpness issues [`#1265`](/mozillareality/firefoxreality/pull/1265)
* [`5f060a2`](/mozillareality/firefoxreality/commit/5f060a2) Pinyin keyboard fixes [`#1272`](/mozillareality/firefoxreality/pull/1272)
* [`18753ac`](/mozillareality/firefoxreality/commit/18753ac) Fix potential crash in DisplayComposingText() [`#1294`](/mozillareality/firefoxreality/pull/1294)
* [`7792779`](/mozillareality/firefoxreality/commit/7792779) Import strings from android-l10n [`#1293`](/mozillareality/firefoxreality/pull/1293)
* [`00c2b56`](/mozillareality/firefoxreality/commit/00c2b56) Fix potential parseInt crashes [`#1286`](/mozillareality/firefoxreality/pull/1286)
* [`cad6589`](/mozillareality/firefoxreality/commit/cad6589) Fix Java crash reporter [`#1280`](/mozillareality/firefoxreality/pull/1280)
* [`2ab63f6`](/mozillareality/firefoxreality/commit/2ab63f6) Avoid Infinite restart loop in the CrashReporterService [`#1202`](/mozillareality/firefoxreality/pull/1202)
* [`8d3547b`](/mozillareality/firefoxreality/commit/8d3547b) Clean up code warnings [`#1279`](/mozillareality/firefoxreality/pull/1279)
* [`1a97eb4`](/mozillareality/firefoxreality/commit/1a97eb4) Recalculating WaveVR hand change before entering the immersive mode. [`#1249`](/mozillareality/firefoxreality/pull/1249)
* [`4337177`](/mozillareality/firefoxreality/commit/4337177) Update upload_symbols.sh to use new script for finding native lib [`#1278`](/mozillareality/firefoxreality/pull/1278)
* [`d8fd5fd`](/mozillareality/firefoxreality/commit/d8fd5fd) Merge pull request #1255 from MozillaReality/WaveFoveatedRender
* [`f8c2a47`](/mozillareality/firefoxreality/commit/f8c2a47) Import strings from android-l10n [`#1277`](/mozillareality/firefoxreality/pull/1277)
* [`622ecb7`](/mozillareality/firefoxreality/commit/622ecb7) Update NoAPI controller to work with Hubs [`#1274`](/mozillareality/firefoxreality/pull/1274)
* [`4223407`](/mozillareality/firefoxreality/commit/4223407) Migrate Bookmarks storage to Android components [`#1251`](/mozillareality/firefoxreality/pull/1251)
* [`86dc513`](/mozillareality/firefoxreality/commit/86dc513) Fix unneeded static keyword inside empty namespace warnings [`#1273`](/mozillareality/firefoxreality/pull/1273)
* [`37a49f3`](/mozillareality/firefoxreality/commit/37a49f3) Import strings from android-l10n [`#1270`](/mozillareality/firefoxreality/pull/1270)
* [`4e11515`](/mozillareality/firefoxreality/commit/4e11515) Prevent controllers from getting deactivated when showing mini menu on Wave (fixes #1262) [`#1266`](/mozillareality/firefoxreality/pull/1266)
* [`221718d`](/mozillareality/firefoxreality/commit/221718d) Bump GV version. Enable MultiView draft extension. [`#1264`](/mozillareality/firefoxreality/pull/1264)
* [`3328dde`](/mozillareality/firefoxreality/commit/3328dde) Add virtual controller to NoAPI immersive mode [`#1256`](/mozillareality/firefoxreality/pull/1256)
* [`1334eb2`](/mozillareality/firefoxreality/commit/1334eb2) Ensure UA override works for redirects [`#1261`](/mozillareality/firefoxreality/pull/1261)
* [`3867d8b`](/mozillareality/firefoxreality/commit/3867d8b) Fix userAgentOverride.json file so youtube pages will load [`#1258`](/mozillareality/firefoxreality/pull/1258)
* [`04a34cc`](/mozillareality/firefoxreality/commit/04a34cc) Add pitch control and framerate to NoAPI [`#1254`](/mozillareality/firefoxreality/pull/1254)
* [`4281b6c`](/mozillareality/firefoxreality/commit/4281b6c) Fix manifest for Oculus Store submission [`#1252`](/mozillareality/firefoxreality/pull/1252)
* [`09fcce8`](/mozillareality/firefoxreality/commit/09fcce8) remove User-Agent overrides, per latest Delight-VR upgrade (fixes issue #1247) [`#1248`](/mozillareality/firefoxreality/pull/1248)
* [`58efa2a`](/mozillareality/firefoxreality/commit/58efa2a) Import strings from android-l10n [`#1250`](/mozillareality/firefoxreality/pull/1250)
* [`da06992`](/mozillareality/firefoxreality/commit/da06992) Update Android components to v0.52 [`#1240`](/mozillareality/firefoxreality/pull/1240)
* [`35c8790`](/mozillareality/firefoxreality/commit/35c8790) Enable 72hz display rate in Oculus Go [`#1239`](/mozillareality/firefoxreality/pull/1239)
* [`6092974`](/mozillareality/firefoxreality/commit/6092974) Import strings from android-l10n [`#1246`](/mozillareality/firefoxreality/pull/1246)
* [`1c7e253`](/mozillareality/firefoxreality/commit/1c7e253) Updating UA override list for third-party updates. [`#1245`](/mozillareality/firefoxreality/pull/1245)
