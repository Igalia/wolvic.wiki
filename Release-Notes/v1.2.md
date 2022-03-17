# What’s new in Firefox Reality v1.2

* Support for new standalone devices with 6 degree-of-freedom head tracking and dual controllers
* Chinese text entry support (Pinyin and Zhuyin)
* Additional European keyboard layouts (German, French, Spanish, Italian)
* Greatly improved Youtube 360° video support
* New English keyboard layout with numpad
* Performance enhancements and bug fixes

# Commits

* [`80b0023`](/mozillareality/firefoxreality/commit/80b0023) Bump GV to 68.0.20190517162900 (fixes #786: `Accept-Language` header) [`#1237`](/mozillareality/firefoxreality/pull/1237)
* [`2416bef`](/mozillareality/firefoxreality/commit/2416bef) Fix yellow focus outlines appearing on some UI elements [`#1236`](/mozillareality/firefoxreality/pull/1236)
* [`039a903`](/mozillareality/firefoxreality/commit/039a903) Show correct enter key label based on input IME options [`#1175`](/mozillareality/firefoxreality/pull/1175)
* [`5e216bb`](/mozillareality/firefoxreality/commit/5e216bb) Block background UI interaction for dialogs [`#1211`](/mozillareality/firefoxreality/pull/1211)
* [`e64f6d1`](/mozillareality/firefoxreality/commit/e64f6d1) Import strings from android-l10n [`#1234`](/mozillareality/firefoxreality/pull/1234)
* [`40e818f`](/mozillareality/firefoxreality/commit/40e818f) Don't disable user control of projection control in auto projection mode, as preselected mode might be wrong. Fixes #925. [`#1232`](/mozillareality/firefoxreality/pull/1232)
* [`22743c5`](/mozillareality/firefoxreality/commit/22743c5) Bump GV to 68.0.20190516093926 [`#1233`](/mozillareality/firefoxreality/pull/1233)
* [`3548007`](/mozillareality/firefoxreality/commit/3548007) load desktop `youtube.com` URL if mobile `m.youtube.com` URL is requested (fixes issue #1229) [`#1230`](/mozillareality/firefoxreality/pull/1230)
* [`d7d24bc`](/mozillareality/firefoxreality/commit/d7d24bc) Import strings from android-l10n [`#1226`](/mozillareality/firefoxreality/pull/1226)
* [`3303d6b`](/mozillareality/firefoxreality/commit/3303d6b) YouTube improvements: enter 360 VR without having to first click YouTube's  Fullscreen button, set automatic 360 Projection on YouTube 360 videos (fixes issue #1215 and issue #1056) [`#1217`](/mozillareality/firefoxreality/pull/1217)
* [`baa8144`](/mozillareality/firefoxreality/commit/baa8144) Reset shifted keyboard status when keyboard is changed [`#1227`](/mozillareality/firefoxreality/pull/1227)
* [`0ccdaf8`](/mozillareality/firefoxreality/commit/0ccdaf8) Use the same widget texture for all settings screens [`#1218`](/mozillareality/firefoxreality/pull/1218)
* [`3bc1f2f`](/mozillareality/firefoxreality/commit/3bc1f2f) Fix uppercase keyboard popup keys [`#1220`](/mozillareality/firefoxreality/pull/1220)
* [`25b120f`](/mozillareality/firefoxreality/commit/25b120f) Prevent keyboard popup-keys group from wrapping to two lines [`#1221`](/mozillareality/firefoxreality/pull/1221)
* [`b3b90a3`](/mozillareality/firefoxreality/commit/b3b90a3) Re-enable Java crash handler [`#1224`](/mozillareality/firefoxreality/pull/1224)
* [`2566225`](/mozillareality/firefoxreality/commit/2566225) add `delight-vr.com` to User-Agent Override list (for `cdn.delight-vr.com` requests)
* [`59af7fc`](/mozillareality/firefoxreality/commit/59af7fc) fix User-Agent Override list for Delight-VR (fixes issue #1212; related to PR #1213)
* [`ce936f2`](/mozillareality/firefoxreality/commit/ce936f2) Upgrade GeckoView to 68.0.20190514094236 to fix #1214 [`#1222`](/mozillareality/firefoxreality/pull/1222)
* [`114f710`](/mozillareality/firefoxreality/commit/114f710) Use local androidx.appcompat aar with android.speech dependencies removed [`#1210`](/mozillareality/firefoxreality/pull/1210)
* [`7f38c54`](/mozillareality/firefoxreality/commit/7f38c54) Adjust Focus touchpad scroll range to be the same with Oculus VR.
* [`d6d0fac`](/mozillareality/firefoxreality/commit/d6d0fac) Make sure tokens used in build_targes.py are valid tag characters
* [`91af207`](/mozillareality/firefoxreality/commit/91af207) Update autograph signing URLs
* [`91f60f2`](/mozillareality/firefoxreality/commit/91f60f2) Update build_targets.py script to us + instead of - to delineate platforms [`#1206`](/mozillareality/firefoxreality/pull/1206)
* [`9498c4d`](/mozillareality/firefoxreality/commit/9498c4d) Bump version to 1.2.
* [`db8e0d4`](/mozillareality/firefoxreality/commit/db8e0d4) Update keyboard placement [`#1203`](/mozillareality/firefoxreality/pull/1203)
* [`b0d1e0b`](/mozillareality/firefoxreality/commit/b0d1e0b) Merge pull request #1204 from MozillaReality/beam-placement
* [`333462f`](/mozillareality/firefoxreality/commit/333462f) Fix language selector layout. Add selected language highlight. [`#1201`](/mozillareality/firefoxreality/pull/1201)
* [`77e3d9d`](/mozillareality/firefoxreality/commit/77e3d9d) fix shift key (fixes issue #1188) [`#1199`](/mozillareality/firefoxreality/pull/1199)
* [`8a63b4c`](/mozillareality/firefoxreality/commit/8a63b4c) Keyboard latest specs [`#1198`](/mozillareality/firefoxreality/pull/1198)
* [`e37551d`](/mozillareality/firefoxreality/commit/e37551d) Refactor keyboard popup characters. Make sure that we have all the characters needed for European languages. [`#1193`](/mozillareality/firefoxreality/pull/1193)
* [`44fbdc2`](/mozillareality/firefoxreality/commit/44fbdc2) add direct links to bleeding-edge developer APKs for each platform generated from Taskcluster builds [`#1172`](/mozillareality/firefoxreality/pull/1172)
* [`51e55d9`](/mozillareality/firefoxreality/commit/51e55d9) Fix shift icons [`#1192`](/mozillareality/firefoxreality/pull/1192)
* [`a1e8c7d`](/mozillareality/firefoxreality/commit/a1e8c7d) Allow keyboard resizing based on language [`#1177`](/mozillareality/firefoxreality/pull/1177)
* [`d5a55ec`](/mozillareality/firefoxreality/commit/d5a55ec) Fix Voice Search crash on a fresh install [`#1185`](/mozillareality/firefoxreality/pull/1185)
* [`e4acc4a`](/mozillareality/firefoxreality/commit/e4acc4a) Clean compositing text when switching keyboard. [`#1189`](/mozillareality/firefoxreality/pull/1189)
* [`aebcc65`](/mozillareality/firefoxreality/commit/aebcc65) Adjust Zhuyin special keys position. [`#1182`](/mozillareality/firefoxreality/pull/1182)
* [`854277b`](/mozillareality/firefoxreality/commit/854277b) Bump GeckoView to 68.0.20190509033505 [`#1187`](/mozillareality/firefoxreality/pull/1187)
* [`b279469`](/mozillareality/firefoxreality/commit/b279469) Detect which hand each controller is in [`#1162`](/mozillareality/firefoxreality/pull/1162)
* [`83cbc8c`](/mozillareality/firefoxreality/commit/83cbc8c) Add space key label translation entry [`#1184`](/mozillareality/firefoxreality/pull/1184)
* [`13808e7`](/mozillareality/firefoxreality/commit/13808e7) According to words' width to add rows. [`#1173`](/mozillareality/firefoxreality/pull/1173)
* [`7de587e`](/mozillareality/firefoxreality/commit/7de587e) Implement italian keyboard [`#1178`](/mozillareality/firefoxreality/pull/1178)
* [`b2632d5`](/mozillareality/firefoxreality/commit/b2632d5) Implement french keyboard [`#1174`](/mozillareality/firefoxreality/pull/1174)
* [`5015c6c`](/mozillareality/firefoxreality/commit/5015c6c) Implement german keyboard [`#1176`](/mozillareality/firefoxreality/pull/1176)
* [`8e891de`](/mozillareality/firefoxreality/commit/8e891de) Zhuyin input [`#1161`](/mozillareality/firefoxreality/pull/1161)
* [`17e02b5`](/mozillareality/firefoxreality/commit/17e02b5) Implement Spanish keyboard [`#1158`](/mozillareality/firefoxreality/pull/1158)
* [`62c5d3f`](/mozillareality/firefoxreality/commit/62c5d3f) use consistent typeface in Media Transport Controls, remove "Open Sans" (fixes issue #1166)
* [`9683a54`](/mozillareality/firefoxreality/commit/9683a54) icons refresh (fixes issue #1107)
* [`f0c5f45`](/mozillareality/firefoxreality/commit/f0c5f45) Implement keyboard language selection popup
* [`66c10b6`](/mozillareality/firefoxreality/commit/66c10b6) Fix missed keys on the keyboard [`#1159`](/mozillareality/firefoxreality/pull/1159)
* [`212e03f`](/mozillareality/firefoxreality/commit/212e03f) Focus Plus support [`#1149`](/mozillareality/firefoxreality/pull/1149)
* [`61068fe`](/mozillareality/firefoxreality/commit/61068fe) fix unclosed Markdown
* [`7490742`](/mozillareality/firefoxreality/commit/7490742) add more debugging tips for Build Variants and recording Oculus videos
* [`e3b060a`](/mozillareality/firefoxreality/commit/e3b060a) Fix HTC Release builds
* [`20b8c36`](/mozillareality/firefoxreality/commit/20b8c36) Keyboard refinements [`#1155`](/mozillareality/firefoxreality/pull/1155)
* [`67a8528`](/mozillareality/firefoxreality/commit/67a8528) Hide tray when Keyboard is visible [`#1153`](/mozillareality/firefoxreality/pull/1153)
* [`30b8ce4`](/mozillareality/firefoxreality/commit/30b8ce4) Merge pull request #1157 from MozillaReality/experimental-disable-r8
* [`4f55475`](/mozillareality/firefoxreality/commit/4f55475) Fix instructions for updating `third_party` repository in README.md.
* [`a555d88`](/mozillareality/firefoxreality/commit/a555d88) Implement Chinese Pinyin keyboard  [`#1116`](/mozillareality/firefoxreality/pull/1116)
* [`cf09d39`](/mozillareality/firefoxreality/commit/cf09d39) tweak Oculus 3DoF icon dimensions
* [`14c81cf`](/mozillareality/firefoxreality/commit/14c81cf) refactor, fix "Settings" > "Controller Options" icons (fixes issue #1138)
* [`2fa1142`](/mozillareality/firefoxreality/commit/2fa1142) Upgrade to WaveVR SDK 3.0.2 [`#1139`](/mozillareality/firefoxreality/pull/1139)
* [`ce9dd1e`](/mozillareality/firefoxreality/commit/ce9dd1e) Fix UI scaling issues [`#1144`](/mozillareality/firefoxreality/pull/1144)
* [`04a9479`](/mozillareality/firefoxreality/commit/04a9479) Prevent disabled controllers from getting focus [`#1136`](/mozillareality/firefoxreality/pull/1136)
* [`e475629`](/mozillareality/firefoxreality/commit/e475629) Allow release tags to control what APKs get built [`#1132`](/mozillareality/firefoxreality/pull/1132)
* [`6158a97`](/mozillareality/firefoxreality/commit/6158a97) Import strings from android-l10n [`#1133`](/mozillareality/firefoxreality/pull/1133)
* [`b1e14e4`](/mozillareality/firefoxreality/commit/b1e14e4) Fix snakeyaml duplicated dependency error
* [`b17cbaf`](/mozillareality/firefoxreality/commit/b17cbaf) English keyboard redesign [`#1050`](/mozillareality/firefoxreality/pull/1050)
* [`75cf0e7`](/mozillareality/firefoxreality/commit/75cf0e7) Add snakeyaml to deps [`#1082`](/mozillareality/firefoxreality/pull/1082)
