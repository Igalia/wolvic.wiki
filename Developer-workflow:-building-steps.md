# Building steps

## Compiling Wolvic

More details are available at 

* https://github.com/Igalia/wolvic


These are the basic commands:

    git clone git@github.com:Igalia/wolvic.git

    cd wolvic

    git clone https://github.com/Igalia/wolvic-third-parties.git third_party

    git submodule update --init --recursive

The `third_party` folder can be updated like this:

    pushd third_party && git fetch && git checkout main && git rebase origin/main && git submodule update --init --recursive --remote && popd

Open the `wolvic` folder in Android Studio and wait for the project to sync. Select the appropriate build variant for your device. For example, if you are developing on the Meta Quest:

    Module:  :app
    Active Build Variant:  oculusvrArm64WorldDebug
    Active ABI:  arm64-v8a

Finally, compile with:

    Build > Make project

And verify that the code compiles without problems.

If you have already set up a device, you can now launch the app with:

    Run > Run 'app'


## Optional: compiling Gecko

These are the instructions to compile the Gecko library and use it in
Wolvic.

Gecko is Firefox's Web engine, the library that interprets the source code of a website and paints it on the screen.

We had to add a few changes in the past, which is why Wolvic currently uses a fork of Gecko. Without these changes, at the moment Wolvic can
not display VR experiences in the Web.

Note: compiling Gecko is not strictly required to run Wolvic, which can also use the upstream version (but with limited functionality).

Our fork is located in this repository:

*  https://github.com/Igalia/gecko-dev/

Here are the instructions to compile it.


### 1) Get the code:

    git clone git@github.com:Igalia/gecko-dev.git


### 2) Enter the project folder:

    cd gecko-dev


### 3) Change to the "FIREFOX_103_0_2_RELEASE" branch:

    git checkout FIREFOX_103_0_2_RELEASE


### 4) Configure the build with this tool:

    ./mach bootstrap

When prompted, select this option:

    4. GeckoView/Firefox for Android

The script will install a bunch of packages required to compile the project inside the `~/.mozbuild` folder and save the configuration in the `mozconfig` file.

(The packages in `~/.mozbuild` take up several GB of space; if needed, it is safe to delete them after compiling the project).


### 5) Edit the `mozconfig` file

Edit the file `mozconfig` in the `gecko-dev` folder and ensure that these two lines are present and not in a comment:

    ac_add_options --enable-application=mobile/android
    ac_add_options --target=aarch64


### 6) Build Gecko

Build Gecko with:

    ./mach build

(This will take a long time.)


### 7) Configure Wolvic

Now, let's configure Wolvic to use the new library. Go to the folder with the Wolvic source code and add two new lines in the file `local.properties`

    dependencySubstitutions.geckoviewTopsrcdir=<PATH TO gecko-dev>
    dependencySubstitutions.geckoviewTopobjdir=<PATH TO gecko-dev>/obj-aarch64-unknown-linux-android

These lines will tell Wolvic where to look for the alternative version
of the library.


For example, in my system the wolvic source code is in

    /home/MY_NAME/Projects/wolvic/wolvic

and the gecko-dev project is in

    /home/MY_NAME/Projects/wolvic/gecko-dev

The file to be modified is in

    /home/MY_NAME/Projects/wolvic/wolvic/local.properties

So the two lines to be added are:

    dependencySubstitutions.geckoviewTopsrcdir=/home/MY_NAME/Projects/wolvic/gecko-dev
    dependencySubstitutions.geckoviewTopobjdir=/home/MY_NAME/Projects/wolvic/gecko-dev/obj-aarch64-unknown-linux-android


> **Note**  
> If you are using gecko stable branch, you also need to switch the gecko branch from `release` into `nightly` or `beta` in
> ```bash
> /home/MY_NAME/Projects/wolvic/wolvic/local.properties/app/build.gradle
> ```
> substitute-local-geckoview will only substitute GeckoView nightly or beta branch with local GeckoView

### 8) Open the Wolvic project in Android Studio.


### 9) Update the project in Android Studio:

    File > Sync project with Gradle files
    Build > Clean Project
    Build > Make Project

If things have worked correctly, in the "Build" section (bottom bar) there should be a log line saying something like:

    [substitute-local-geckoview] Will substitute GeckoView (geckoview-{nightly,beta}) with local GeckoView (geckoview-default) from …

#### Cmake

Bear in mind that Android Studio [will look](https://developer.android.com/studio/projects/install-ndk#vanilla_cmake) into the system's PATH for the appropriated version of the cmake binary. It's important to use the version provided by the Android SDK, so its important to avoid conflicts with the system's cmake. 

Alternatively, it's possible to specify the cmake's path in the ```local.properties``` file:

```
# If you set this property, Gradle no longer uses PATH to find CMake.
cmake.dir = "path-to-cmake

```


### 10) Rebuild and install Wolvic

Rebuild and install Wolvic on your device, and check that VR experiences in the Web now work correctly.
