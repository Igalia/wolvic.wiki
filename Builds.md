# Supported Platforms/Build table
| Build      | Supported platforms | Supported architectures | Notes |
| :----: | :----: | :----: | :----: |
| oculusvr | Oculus Go, Oculus Quest | arm <br> arm64| |
| oculusvr3dofStore | Oculus Go | arm <br> arm64 | NOT FOR TESTING, STORES ONLY |
| oculusvrStore | Oculus Quest | arm <br> arm64 | NOT FOR TESTING, STORES ONLY |
| svr | Qualcomm Snapdragon VR<br> ODG | arm <br> arm64 | |
| wavevr | Vice Focus <br> Vive Focus Plus <Pico> | arm <br> arm64 | |
| wavevrStore | Vice Focus <br> Vive Focus Plus <Pico> | arm <br> arm64 | NOT FOR TESTING, STORES ONLY |
| googlevr | Lenovo Mirage | arm <br> arm64 | |
| noapi | Android emulator | x86 <br> arm64 | Emulator |

# Official Releases
[Latest release](https://github.com/MozillaReality/FirefoxReality/releases/latest)

[Release history](https://github.com/MozillaReality/FirefoxReality/releases)

# Staging

The latest Taskcluster build from main is always linked from https://community-tc.services.mozilla.com/tasks/index/project.firefoxreality/main

To find the Taskcluster build for a particular commit to main:
1. Go to https://github.com/MozillaReality/FirefoxReality/commits/main
2. Click on the green check mark (a red `x` means it failed)
3. If there is only a staging build clicking the green check mark will open the taskcluster build for that commit to main.
4. If it is also a release build, the green check will have a drop down with a link for the release build and a link for the staging build of that commit.

# Build name anatomy
| App name | Version | Version code | Platform | Architecture | Build type | File name |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| FirefoxReality | 1.2 | 31652030 | googlevr | arm | release-signed-aligned | FirefoxReality-1.2-31652030-googlevr-arm-release-signed-aligned.apk |
| FirefoxReality | 1.2 | 31652030 | googlevr | arm | staging-signed-aligned | FirefoxReality-1.2-31652030-googlevr-arm-staging-signed-aligned.apk |
| FirefoxReality | 1.2 | 31652030 | googlevr | arm | debug | FirefoxReality-1.2.3-31652030-googlevr-arm-debug.apk |