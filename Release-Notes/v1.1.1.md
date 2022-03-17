# Improvements
- [fixed bugs] Gained performance of VR and 2D rendering.
- [fixed bugs] Fixed regressions with 360 video playback (due to User-Agent sniffing).

## Developers
- [browser compat] JavaScript prompts work: alert, confirm, prompt.
- [new feature] The URL of the Default Start Homepage is now able to be changed (from Settings > Developer Options).

# Commits
* [`a52d544`](/mozillareality/firefoxreality/commit/a52d544) Exit fullscreen on VR video exit when autoenter is used ([#906](/mozillareality/firefoxreality/pull/906))
* [`5296ec6`](/mozillareality/firefoxreality/commit/5296ec6) add UA overrides for sites that use DelightVR player (fixes issue [#903](/mozillareality/firefoxreality/pull/903) and WebCompat issue [#22349](/mozillareality/firefoxreality/pull/22349)) ([#904](/mozillareality/firefoxreality/pull/904))
* [`2096a29`](/mozillareality/firefoxreality/commit/2096a29) Fix user agent override when the page has iframes. ([#910](/mozillareality/firefoxreality/pull/910))
* [`f666370`](/mozillareality/firefoxreality/commit/f666370) Fixes [#435](/mozillareality/firefoxreality/pull/435) Added support for alert/prompt/confirm ([#905](/mozillareality/firefoxreality/pull/905))
* [`853b724`](/mozillareality/firefoxreality/commit/853b724) Fix loading icon stuck on startup or pause/resume ([#897](/mozillareality/firefoxreality/pull/897))
* [`d32cabc`](/mozillareality/firefoxreality/commit/d32cabc) Hide tray in resize mode ([#900](/mozillareality/firefoxreality/pull/900))
* [`e58f70c`](/mozillareality/firefoxreality/commit/e58f70c) Fix URL vanishes after exiting fullscreen ([#909](/mozillareality/firefoxreality/pull/909))
* [`4b02aea`](/mozillareality/firefoxreality/commit/4b02aea) Fixes [#350](/mozillareality/firefoxreality/pull/350) Personalized homepage ([#891](/mozillareality/firefoxreality/pull/891))
* [`3409459`](/mozillareality/firefoxreality/commit/3409459) Fix read clear color on layers ([#899](/mozillareality/firefoxreality/pull/899))
* [`f4868c7`](/mozillareality/firefoxreality/commit/f4868c7) Upgrade GeckoView to 66.0.20181217093726
* [`52b7e36`](/mozillareality/firefoxreality/commit/52b7e36) Fixes [#834](/mozillareality/firefoxreality/pull/834) [#835](/mozillareality/firefoxreality/pull/835) Bookmarks resize issues ([#888](/mozillareality/firefoxreality/pull/888))
* [`49ccd1b`](/mozillareality/firefoxreality/commit/49ccd1b) Fixes [#846](/mozillareality/firefoxreality/pull/846) [#849](/mozillareality/firefoxreality/pull/849) [#860](/mozillareality/firefoxreality/pull/860) Fixes keyboard focus issues ([#889](/mozillareality/firefoxreality/pull/889))
* [`b230f01`](/mozillareality/firefoxreality/commit/b230f01) Fixes [#887](/mozillareality/firefoxreality/pull/887) Merge localpages.xml and strings.xml ([#894](/mozillareality/firefoxreality/pull/894))
* [`0a07110`](/mozillareality/firefoxreality/commit/0a07110) add command for updating `third_party` ([#893](/mozillareality/firefoxreality/pull/893))
* [`95098ff`](/mozillareality/firefoxreality/commit/95098ff) Make l10n paths more common, add l10n.toml config for checks ([#882](/mozillareality/firefoxreality/pull/882))
* [`459b47f`](/mozillareality/firefoxreality/commit/459b47f) Bump FxR version to 1.1.1
* [`a24d68f`](/mozillareality/firefoxreality/commit/a24d68f) Enable ETC2 compressed textures and add tool to generate them from raw assets ([#892](/mozillareality/firefoxreality/pull/892))
* [`91d4710`](/mozillareality/firefoxreality/commit/91d4710) Oculus touch controller ([#873](/mozillareality/firefoxreality/pull/873))
* [`3c74e37`](/mozillareality/firefoxreality/commit/3c74e37) Upgrade to GeckoView 65.0.20181121100030
* [`6382776`](/mozillareality/firefoxreality/commit/6382776) Ensure signed APKs are archived.
* [`ab56151`](/mozillareality/firefoxreality/commit/ab56151) Fix zipalign APK issue
* [`d2f7e44`](/mozillareality/firefoxreality/commit/d2f7e44) Merge pull request [#871](/mozillareality/firefoxreality/pull/871) from MozillaReality/private-state-restore
* [`3a38f64`](/mozillareality/firefoxreality/commit/3a38f64) Fixes [#671](/mozillareality/firefoxreality/pull/671) Tray doesn't indicate private icon on when restoring
* [`1120148`](/mozillareality/firefoxreality/commit/1120148) Fixes for Android Pie ([#866](/mozillareality/firefoxreality/pull/866))
* [`69ab234`](/mozillareality/firefoxreality/commit/69ab234) Improve border aliasing. Enable transparent border on all platforms. ([#868](/mozillareality/firefoxreality/pull/868))
* [`3450f2d`](/mozillareality/firefoxreality/commit/3450f2d) Merge pull request [#859](/mozillareality/firefoxreality/pull/859) from MozillaReality/l10n-updates-zh-tw
* [`8f75568`](/mozillareality/firefoxreality/commit/8f75568) fix typo in variable interpolation in `es-ES` locale for `permission_persistent_storage` string
* [`c5f1b17`](/mozillareality/firefoxreality/commit/c5f1b17) Catch unhandled URISyntaxException when parsing URLs for UA override. Fixes [#848](/mozillareality/firefoxreality/pull/848) ([#857](/mozillareality/firefoxreality/pull/857))
* [`0c9175f`](/mozillareality/firefoxreality/commit/0c9175f) update v1.1 strings for "zh-TW" locale (fixes issue [#858](/mozillareality/firefoxreality/pull/858))
* [`9e66e70`](/mozillareality/firefoxreality/commit/9e66e70) Don't remember fullscreen resize on restart ([#856](/mozillareality/firefoxreality/pull/856))
* [`f88f5cf`](/mozillareality/firefoxreality/commit/f88f5cf) Improve VR video quality on platforms not using layers ([#853](/mozillareality/firefoxreality/pull/853))
* [`9cf66ae`](/mozillareality/firefoxreality/commit/9cf66ae) Fix resize drag handles placed behind the window ([#854](/mozillareality/firefoxreality/pull/854))
