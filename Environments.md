You may want to iterate rapidly with customizing the environment in Wolvic. In order to do so, you will need one developer tool (`adb`) and to change a few settings.

# Install `adb` and put the device into Developer Mode

Please follow the instructions [here](https://developer.oculus.com/documentation/native/android/mobile-device-setup/#enable-developer-mode) for enabling Developer Mode on the Oculus Quest2.


# Uploading a new environment

As long as **Enable Environment Override** is enabled, Wolvic will look in the `/storage/emulated/0/Android/data/com.igalia.wolvic/files/skybox` directory for `.png`, `.jpg`, or `.ktx` files.

Environments should be produced in a [cubemap format](https://www.reddit.com/r/oculus/comments/9g8not/firefox_reality_10_rc_is_available/e64h7bv). There are a couple of **[examples in-tree](https://github.com/Igalia/wolvic/tree/main/app/src/main/assets/cubemap)**.

You will then push that directory to the appropriate place on the device using `adb`. An example of pushing the `wolvic` skybox from the local PC folder to the above device directory is below:

```bash
$ SKYBOXPATH=/storage/emulated/0/Android/data/com.igalia.wolvic/files/skybox
# Remove current skybox files
$ adb shell rm -r $SKYBOXPATH
# Create the directory
$ adb shell mkdir $SKYBOXPATH
$ adb push wolvic/* $SKYBOXPATH
```

# Enabling custom environments

Launch Wolvic. In the **Settings** panel, select **Environments**, and turn on **Enable Environment Override**. The new custom environment should now be displayed.