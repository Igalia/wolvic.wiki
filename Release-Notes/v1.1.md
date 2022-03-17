### New features
1. Improved theater mode with 360° video-playback support
2. Additional significant localization in browser UI (e.g., Settings, URL Bar, etc.):
    - Chinese (Mandarin: Simplified & Traditional)
    - French
    - Italian
    - German
    - Spanish
    - Japanese
    - Korean
3. Expanded Voice-Search support for new localized languages
4. Bookmarks (saving and viewing; cross-device syncing coming soon)
5. Automatic search suggestions in URL bar

### Improvements
1. Numerous improved performance of 2D-UI experience
2. WebVR stability
3. Added some missing keys to keyboard
4. General stability fixes
5. New VR user agent to improve web compatibility
6. Improvements to Fullscreen video playback
7. Added MSAA (default to 2x)
8. Visual refinements to the URL bar
9. Fixed [top application crashes](https://crash-stats.mozilla.com/topcrashers/?product=FirefoxReality)
10. Fixed [volume controls for website content](https://github.com/MozillaReality/FirefoxReality/issues/713)
11. Removed [sound effects for UI navigation](https://github.com/MozillaReality/FirefoxReality/issues/751)

### All commits [between `1.0.1` and `1.1d`](https://github.com/MozillaReality/FirefoxReality/compare/1.0.1...1.1d)
* [`dcb38f3`](/mozillareality/firefoxreality/commit/dcb38f3) Fix crash reporting and telemetry switches always show off. Fixes [#844](/mozillareality/firefoxreality/pull/844)
* [`f5e522d`](/mozillareality/firefoxreality/commit/f5e522d) Fix exit fullscreen viewport scaling issues. Fixes [#833](/mozillareality/firefoxreality/pull/833) ([#845](/mozillareality/firefoxreality/pull/845))
* [`b92a5e6`](/mozillareality/firefoxreality/commit/b92a5e6) Fix onCurrentSessionChange listener notification on new Session (e.g. popup) ([#842](/mozillareality/firefoxreality/pull/842))
* [`cc5f95d`](/mozillareality/firefoxreality/commit/cc5f95d) Prevent auto-zooming when form field gets focus. Fixes [#755](/mozillareality/firefoxreality/pull/755) ([#838](/mozillareality/firefoxreality/pull/838))
* [`e133c83`](/mozillareality/firefoxreality/commit/e133c83) Fix splash on Oculus
* [`30f6d4e`](/mozillareality/firefoxreality/commit/30f6d4e) Call surfaceChanged on private browsing session change
* [`baa4947`](/mozillareality/firefoxreality/commit/baa4947) Fix MSAA
* [`348c3c1`](/mozillareality/firefoxreality/commit/348c3c1) keep keyboard open upon pressing Clear icon in URL bar (fixes issue [#742](/mozillareality/firefoxreality/pull/742)) ([#830](/mozillareality/firefoxreality/pull/830))
* [`a9da13e`](/mozillareality/firefoxreality/commit/a9da13e) Video projection selection via URL parameter ([#746](/mozillareality/firefoxreality/pull/746))
* [`38cd26a`](/mozillareality/firefoxreality/commit/38cd26a) Fixes Bookmarks resizing issues ([#820](/mozillareality/firefoxreality/pull/820))
* [`b89303c`](/mozillareality/firefoxreality/commit/b89303c) Fix duplicated surface changed calls with layers ([#831](/mozillareality/firefoxreality/pull/831))
* [`4a3d928`](/mozillareality/firefoxreality/commit/4a3d928) Fixes [#772](/mozillareality/firefoxreality/pull/772) Localization UI adjustments ([#827](/mozillareality/firefoxreality/pull/827))
* [`17467e1`](/mozillareality/firefoxreality/commit/17467e1) Disable Media Control buttons for non-video sources ([#796](/mozillareality/firefoxreality/pull/796))
* [`85c2cc3`](/mozillareality/firefoxreality/commit/85c2cc3) Fix remove media from the state list on unload
* [`4cf3993`](/mozillareality/firefoxreality/commit/4cf3993) Fixes [#750](/mozillareality/firefoxreality/pull/750) Wrong icon/look with new Resize Mode icons ([#829](/mozillareality/firefoxreality/pull/829))
* [`be7c603`](/mozillareality/firefoxreality/commit/be7c603) temporarily disable loud sounds for now (fixes issue [#751](/mozillareality/firefoxreality/pull/751)) ([#813](/mozillareality/firefoxreality/pull/813))
* [`6307d91`](/mozillareality/firefoxreality/commit/6307d91) Disable polymer on youtube via URL override ([#824](/mozillareality/firefoxreality/pull/824))
* [`c48ec49`](/mozillareality/firefoxreality/commit/c48ec49) Merge pull request [#731](/mozillareality/firefoxreality/pull/731) from RangerMauve/patch-1
* [`91f390f`](/mozillareality/firefoxreality/commit/91f390f) minor rephrasing for clip-in Daydream VR
* [`3b9d783`](/mozillareality/firefoxreality/commit/3b9d783) Implement larger window on fullscreen. Handle video quality changes during VR playback. ([#823](/mozillareality/firefoxreality/pull/823))
* [`7af80bd`](/mozillareality/firefoxreality/commit/7af80bd) Fixes domains not completed correctly ([#828](/mozillareality/firefoxreality/pull/828))
* [`9426226`](/mozillareality/firefoxreality/commit/9426226) Fix stuck in fullscreen mode when exiting private browsing. Fixes [#739](/mozillareality/firefoxreality/pull/739) ([#798](/mozillareality/firefoxreality/pull/798))
* [`49290ad`](/mozillareality/firefoxreality/commit/49290ad) Stop the throbber while switching sessions ([#821](/mozillareality/firefoxreality/pull/821))
* [`a1f7bdc`](/mozillareality/firefoxreality/commit/a1f7bdc) Fixes [#634](/mozillareality/firefoxreality/pull/634) Selecting language for voice input ([#728](/mozillareality/firefoxreality/pull/728))
* [`40bfeac`](/mozillareality/firefoxreality/commit/40bfeac) Fix 360 video layer after a source quad layer resize ([#822](/mozillareality/firefoxreality/pull/822))
* [`ff588a2`](/mozillareality/firefoxreality/commit/ff588a2) Fixes [#783](/mozillareality/firefoxreality/pull/783) Suggestion widget crash ([#819](/mozillareality/firefoxreality/pull/819))
* [`b4fd780`](/mozillareality/firefoxreality/commit/b4fd780) Recreate SwapChain on layer resize.   ANativeWindow_setBuffersGeometry() is not reliable. ([#816](/mozillareality/firefoxreality/pull/816))
* [`e92f5a3`](/mozillareality/firefoxreality/commit/e92f5a3) Fix black quad on the browser window before the first composite. ([#815](/mozillareality/firefoxreality/pull/815))
* [`a38266e`](/mozillareality/firefoxreality/commit/a38266e) Improve layer blending. Fix beam black halo. ([#814](/mozillareality/firefoxreality/pull/814))
* [`af3edb9`](/mozillareality/firefoxreality/commit/af3edb9) Update GV. Add helper comments.
* [`7dde4b0`](/mozillareality/firefoxreality/commit/7dde4b0) Fixes [#347](/mozillareality/firefoxreality/pull/347): Bookmarks support ([#760](/mozillareality/firefoxreality/pull/760))
* [`2fbe10a`](/mozillareality/firefoxreality/commit/2fbe10a) Fixes [#784](/mozillareality/firefoxreality/pull/784): Voice search UI fails to show after granting permission ([#811](/mozillareality/firefoxreality/pull/811))
* [`022461c`](/mozillareality/firefoxreality/commit/022461c) Remove vertical scrollbar in fullscreen video projection menus. Fixes [#763](/mozillareality/firefoxreality/pull/763). ([#797](/mozillareality/firefoxreality/pull/797))
* [`22ee10e`](/mozillareality/firefoxreality/commit/22ee10e) Fixes [#806](/mozillareality/firefoxreality/pull/806) Controller back button on Go stops working after suggestions dialog shown ([#807](/mozillareality/firefoxreality/pull/807))
* [`d70ef7d`](/mozillareality/firefoxreality/commit/d70ef7d) Fixes [#804](/mozillareality/firefoxreality/pull/804) Update strings for Japanese v1.1 version ([#808](/mozillareality/firefoxreality/pull/808))
* [`54b55a0`](/mozillareality/firefoxreality/commit/54b55a0) Refactor pointer code. Support layers for pointer. ([#788](/mozillareality/firefoxreality/pull/788))
* [`743a8df`](/mozillareality/firefoxreality/commit/743a8df) Merge pull request [#698](/mozillareality/firefoxreality/pull/698) from MozillaReality/developer-panel-fix
* [`4582bf8`](/mozillareality/firefoxreality/commit/4582bf8) Fix back button for Oculus ([#800](/mozillareality/firefoxreality/pull/800))
* [`86b152d`](/mozillareality/firefoxreality/commit/86b152d) Fixes [#697](/mozillareality/firefoxreality/pull/697) [#734](/mozillareality/firefoxreality/pull/734) The Developer panel closes when and EditText is focused
* [`3402169`](/mozillareality/firefoxreality/commit/3402169) Fix video reprojection issue with layers
* [`453bd4a`](/mozillareality/firefoxreality/commit/453bd4a) Fix crash on start up for noApi
* [`db7e37f`](/mozillareality/firefoxreality/commit/db7e37f) Use lockHardwareCanvas on UI rendering ([#789](/mozillareality/firefoxreality/pull/789))
* [`5e4f9cf`](/mozillareality/firefoxreality/commit/5e4f9cf) Implement TimeWarp Layers ([#778](/mozillareality/firefoxreality/pull/778))
* [`5488d24`](/mozillareality/firefoxreality/commit/5488d24) Add user agent override list support. (fixes [#488](/mozillareality/firefoxreality/pull/488)) ([#777](/mozillareality/firefoxreality/pull/777))
* [`76881bd`](/mozillareality/firefoxreality/commit/76881bd) Reorder touchpad and trigger button of WaveVR. ([#781](/mozillareality/firefoxreality/pull/781))
* [`8b0085a`](/mozillareality/firefoxreality/commit/8b0085a) Merge pull request [#773](/mozillareality/firefoxreality/pull/773) from MozillaReality/url-highlight
* [`5fcf006`](/mozillareality/firefoxreality/commit/5fcf006) Fixed @ symbol ([#771](/mozillareality/firefoxreality/pull/771))
* [`ad48dcb`](/mozillareality/firefoxreality/commit/ad48dcb) Fixes [#476](/mozillareality/firefoxreality/pull/476) Fixes URL bar focus handling and cursor positioning
* [`3b3279b`](/mozillareality/firefoxreality/commit/3b3279b) Make sure the back button only triggers one back event. Fixes [#768](/mozillareality/firefoxreality/pull/768) ([#769](/mozillareality/firefoxreality/pull/769))
* [`6c5e28e`](/mozillareality/firefoxreality/commit/6c5e28e) Fixes [#617](/mozillareality/firefoxreality/pull/617) [#738](/mozillareality/firefoxreality/pull/738) - Do not refresh URL bar on load request ([#765](/mozillareality/firefoxreality/pull/765))
* [`803f618`](/mozillareality/firefoxreality/commit/803f618) Enable volume buttons on Oculus Go. Fixes [#713](/mozillareality/firefoxreality/pull/713) ([#766](/mozillareality/firefoxreality/pull/766))
* [`54f045e`](/mozillareality/firefoxreality/commit/54f045e) Fixes [#729](/mozillareality/firefoxreality/pull/729), add localizations to FirefoxReality ([#730](/mozillareality/firefoxreality/pull/730))
* [`8429afa`](/mozillareality/firefoxreality/commit/8429afa) remove installLocation=preferExternal to unbreak Oculus Release build
* [`d90f804`](/mozillareality/firefoxreality/commit/d90f804) fix typo in variable name: `mssa` -> `msaa` ([#740](/mozillareality/firefoxreality/pull/740))
* [`2273bdd`](/mozillareality/firefoxreality/commit/2273bdd) Fix build failure for SVR
* [`eaa4fc5`](/mozillareality/firefoxreality/commit/eaa4fc5) 180/360/3D video support ([#725](/mozillareality/firefoxreality/pull/725))
* [`5eeebbe`](/mozillareality/firefoxreality/commit/5eeebbe) clean up various L10n strings ([#711](/mozillareality/firefoxreality/pull/711))
* [`7c8b949`](/mozillareality/firefoxreality/commit/7c8b949) Fixes a crash hiding the suggestions bar ([#735](/mozillareality/firefoxreality/pull/735))
* [`fe5bacd`](/mozillareality/firefoxreality/commit/fe5bacd) Suggestions bar implementation ([#724](/mozillareality/firefoxreality/pull/724))
* [`5b4c535`](/mozillareality/firefoxreality/commit/5b4c535) Added note about Daydream on phones
* [`e900283`](/mozillareality/firefoxreality/commit/e900283) Turnoff sample storing on voice search ([#712](/mozillareality/firefoxreality/pull/712))
* [`e6d794e`](/mozillareality/firefoxreality/commit/e6d794e) change Error and Private Browsing Pages from XHTML to HTML5, add `<meta charset="utf-8">` (fixes issue [#700](/mozillareality/firefoxreality/pull/700)) ([#710](/mozillareality/firefoxreality/pull/710))
* [`10b4c2c`](/mozillareality/firefoxreality/commit/10b4c2c) Bumping GV to 65.0.20181105100132
* [`19e6b9b`](/mozillareality/firefoxreality/commit/19e6b9b) Add "LIVE" string to strings.xml
* [`63abc46`](/mozillareality/firefoxreality/commit/63abc46) Update GV to 65.0.20181102100033 and fix API changes ([#707](/mozillareality/firefoxreality/pull/707))
* [`4efd107`](/mozillareality/firefoxreality/commit/4efd107) Make VR User Agent the default. Fixes [#478](/mozillareality/firefoxreality/pull/478) ([#704](/mozillareality/firefoxreality/pull/704))
* [`7686578`](/mozillareality/firefoxreality/commit/7686578) Fixes [#612](/mozillareality/firefoxreality/pull/612) [#629](/mozillareality/firefoxreality/pull/629) New UI with more consistent styles ([#703](/mozillareality/firefoxreality/pull/703))
* [`c70b206`](/mozillareality/firefoxreality/commit/c70b206) Add development troubleshooting tips to README. ([#701](/mozillareality/firefoxreality/pull/701))
* [`c4b3b0c`](/mozillareality/firefoxreality/commit/c4b3b0c) Bump GeckoView to 65.0.20181101134442. Fixes [#478](/mozillareality/firefoxreality/pull/478)
* [`d1bb9ec`](/mozillareality/firefoxreality/commit/d1bb9ec) fix typo in Private Browsing splash page (fixes issue [#695](/mozillareality/firefoxreality/pull/695)) ([#696](/mozillareality/firefoxreality/pull/696))
* [`545123e`](/mozillareality/firefoxreality/commit/545123e) add `Bleeding-edge developer APKs` section at top of README ([#667](/mozillareality/firefoxreality/pull/667))
* [`fe3cbe1`](/mozillareality/firefoxreality/commit/fe3cbe1) Improve background dim API ([#662](/mozillareality/firefoxreality/pull/662))
* [`1cd5047`](/mozillareality/firefoxreality/commit/1cd5047) Do not call anything after session.close() ([#670](/mozillareality/firefoxreality/pull/670))
* [`cda30ae`](/mozillareality/firefoxreality/commit/cda30ae) Fixes [#642](/mozillareality/firefoxreality/pull/642) [#643](/mozillareality/firefoxreality/pull/643) Refactored FxR error pages to A-C browser-errorpages component. ([#644](/mozillareality/firefoxreality/pull/644))
* [`06df4a4`](/mozillareality/firefoxreality/commit/06df4a4) Add a user property to disable app relaunch on crash ([#656](/mozillareality/firefoxreality/pull/656))
* [`48d0c5e`](/mozillareality/firefoxreality/commit/48d0c5e) Add strings for video mode ([#661](/mozillareality/firefoxreality/pull/661))
* [`84a5242`](/mozillareality/firefoxreality/commit/84a5242) Improve widget depth sorting ([#663](/mozillareality/firefoxreality/pull/663))
* [`b091086`](/mozillareality/firefoxreality/commit/b091086) Hide home page redirect javascript URLs ([#619](/mozillareality/firefoxreality/pull/619))
* [`5bf4f4b`](/mozillareality/firefoxreality/commit/5bf4f4b) Simplify onLoadRequest allow or deny code ([#660](/mozillareality/firefoxreality/pull/660))
* [`77adfd5`](/mozillareality/firefoxreality/commit/77adfd5) Fix  not throttled events and errors when pointing the remote on the background. Add WordClick listener. Fixes [#664](/mozillareality/firefoxreality/pull/664) ([#666](/mozillareality/firefoxreality/pull/666))
* [`6bbf7ab`](/mozillareality/firefoxreality/commit/6bbf7ab) Update to the latest GV version ([#658](/mozillareality/firefoxreality/pull/658))
* [`d91e456`](/mozillareality/firefoxreality/commit/d91e456) Bump version to 1.1
* [`7d8b8c4`](/mozillareality/firefoxreality/commit/7d8b8c4) Remove old comment
* [`50c53cb`](/mozillareality/firefoxreality/commit/50c53cb) The background (cubemap) environment was looking pixelated due to being sampled with a box filter (GL_NEAREST).  Changing this to GL_LINEAR fixes it.  At the particular resolution of the environments, it's not necessary to create mipmaps or use GL_LINEAR_MIPMAP_LINEAR sampling, as the lower mips would only have a minor effect in the extreme corners of the cube.  If we later support a wider range of resolutions, or sample from this environment map for reflections, then we should generate mips.  Ideally, the environment would be pre-compressed with pre-generated mips, but simply using GL_LINEAR helps a lot for now. ([#653](/mozillareality/firefoxreality/pull/653))
* [`7add37b`](/mozillareality/firefoxreality/commit/7add37b) Null check instances when fading world ([#649](/mozillareality/firefoxreality/pull/649))
* [`26b8a3b`](/mozillareality/firefoxreality/commit/26b8a3b) Fixed environment fade when clicking on Privacy and Bug Report settings ([#650](/mozillareality/firefoxreality/pull/650))
* [`733721b`](/mozillareality/firefoxreality/commit/733721b) Update README.md ([#646](/mozillareality/firefoxreality/pull/646))
* [`60c159d`](/mozillareality/firefoxreality/commit/60c159d) Add localizations notes to the application strings. Fixes [#625](/mozillareality/firefoxreality/pull/625) [#624](/mozillareality/firefoxreality/pull/624) ([#626](/mozillareality/firefoxreality/pull/626))
* [`ec364b0`](/mozillareality/firefoxreality/commit/ec364b0) Adding support for speech library 1.0.5 containing multi-lingual capabilities and the possibility to set a tag do identify the product using the speech API. ([#633](/mozillareality/firefoxreality/pull/633))
* [`388bfe3`](/mozillareality/firefoxreality/commit/388bfe3) Servo support enabled via user.properties ([#498](/mozillareality/firefoxreality/pull/498))
* [`7e614e7`](/mozillareality/firefoxreality/commit/7e614e7) Merge pull request [#637](/mozillareality/firefoxreality/pull/637) from MozillaReality/fix-typo-in-private_browsing_title
* [`487efaa`](/mozillareality/firefoxreality/commit/487efaa) fix typo in `private_browsing_title` L10n string
* [`81cbd41`](/mozillareality/firefoxreality/commit/81cbd41) Java code refactor ([#623](/mozillareality/firefoxreality/pull/623))
* [`bff223d`](/mozillareality/firefoxreality/commit/bff223d) Disable LogUsage lint check (from android components). ([#627](/mozillareality/firefoxreality/pull/627))
* [`2eb9e32`](/mozillareality/firefoxreality/commit/2eb9e32) Merge pull request [#622](/mozillareality/firefoxreality/pull/622) from MozillaReality/Manishearth-patch-1
* [`dc29d83`](/mozillareality/firefoxreality/commit/dc29d83) nit: add hyphens and punctuation
* [`b86b21c`](/mozillareality/firefoxreality/commit/b86b21c) Mention third_party repo is mozilla-only, provide alternatives
* [`0233ae2`](/mozillareality/firefoxreality/commit/0233ae2) Add missing setup info about building for devices
* [`a3e6668`](/mozillareality/firefoxreality/commit/a3e6668) Support added for loading local files through file:// handler ([#605](/mozillareality/firefoxreality/pull/605))
* [`73cba99`](/mozillareality/firefoxreality/commit/73cba99) Fixed focus handling for VoiceSearch ([#609](/mozillareality/firefoxreality/pull/609))
* [`4d6344f`](/mozillareality/firefoxreality/commit/4d6344f) Refactored Developer Options code ([#607](/mozillareality/firefoxreality/pull/607))
* [`0ad0545`](/mozillareality/firefoxreality/commit/0ad0545) Improved focus handling ([#608](/mozillareality/firefoxreality/pull/608))
* [`93ece9d`](/mozillareality/firefoxreality/commit/93ece9d) Use Mozilla Android Components 0.26.0 from maven.mozilla.org. ([#606](/mozillareality/firefoxreality/pull/606))
* [`7d8f642`](/mozillareality/firefoxreality/commit/7d8f642) Fix version build date in settings widget
* [`e674612`](/mozillareality/firefoxreality/commit/e674612) add --console=plane to GVR gradlew call
* [`bf9850e`](/mozillareality/firefoxreality/commit/bf9850e) Pass --console=plain into gradlew for taskcluster builds to make output easier to read in the run log
