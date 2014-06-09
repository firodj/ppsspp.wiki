###Basic build instructions

(for more detailed instructions, see [the development page][ppsspp-devel])

First of all, after having checked out the source, don't forget to
run:

    git submodule update --init
 
in order to get the "native" library.

###Prerequisites

**Platforms**
* **Windows ::** Microsoft Visual Studio 2013 (or Express for Windows Desktop) or higher.
* **Linux ::** gcc/g++. Debian/Ubuntu uses the `build-essential` package. Fedora/RHEL uses the "Development Tools" package group.
* **Mac OS X ::** Xcode Command Line Tools. You will also need [Homebrew](http://brew.sh/) installed with the `sdl` package (`brew install sdl`).
* **Android ::** You should have the latest SDK and NDK installed.
* **Blackberry ::** You should have the [latest Native SDK][blackberry-ndk] installed. Minimum version of 10.2.0 is required.
* **Symbian ::** You need [GCC 4.7.3][symbian-gcc] from xsacha's github and the final edition of the Nokia Qt SDK.
* **iOS ::** OS X 10.9 Mavericks with Xcode 5 installed, preferably with iPhoneOS7.0.sdk. If compiling an unsigned binary intended for jailbroken platforms, you also need [iOSOpenDev](http://iosopendev.com/) installed with a patched iPhoneOS SDK (`iod-setup sdk`)

**Compilers**
* **GCC ::** Minimum version of 4.7.3 is required. Anything earlier will be unable to do c++11
* **Clang ::** Minimum version of 3.4 is required.
* **MSVC ::** Minimum version of MSVC 2012 is required. Anything earlier will be unable to do c++11 

**Build Systems or Frontends**
* **CMake ::** Minimum version of 2.8.8 is required.
* **Qt ::** Minimum version of 4.7 is required. All versions of Qt5 are known to work.
* **SDL ::** To target the SDL frontend, install the libsdl1.2 development headers. This is called libsdl1.2-dev on Debian/Ubuntu, SDL-devel on Fedora/RHEL, sdl12 on BSD ports.

Now, the actual building:

###Building for Windows

Open the solution and just build, it'll work. You may just need
to set up a path or two to the Windows SDK (which includes the DX SDK)
nowadays. A step-by-step compiling guide can be found [here](http://forums.ppsspp.org/showthread.php?tid=5231).

###Building for Android

Install the Android SDK and NDK.

To build the native C/C++ part, from a shell or command prompt, run:

    ./ab.sh 

or, on Windows:

    ab.cmd 

in android/. You may need to tweak the paths in the ab file.

Then just open the project in Eclipse and run on your device.
When you make changes to the native code, you may have to refresh
or add a few spaces to PPSSPPActivity.java for Eclipse to rebuild
the APK when you run it on your device the next time.

### Building for Qt platforms (recommended)

The Qt frontend currently supports Windows, Linux, Mac OSX,
Blackberry 10, Symbian, Meego, Maemo and any other platform that has
Qt available.

A Qt-based frontend is available in the Qt/ dir.
Open PPSSPPQt.pro with [Qt Creator 2.6+][qt-creator].
Install SDL 1.2 if you want to use USB Gamepad.
If the build has an error about QAudioOutput:
- Install the package "qtmobility-dev"

For building the package via command-line, you will need to
ensure Qt4 or Qt5 is installed for your target platform
(on Linux: Development libraries of `qt4-qmake`, `libqt4-opengl` and `libqt4` for Qt4 and also `qt5-qmake` and `qtmultimedia5-dev` package for Qt5). After installing
these package components, simply open up the terminal and:

    qmake-qt4 ~/path/to/ppsspp/Qt/PPSSPPQt.pro  
    make
Note: If you want to build under Qt5, check the `qmake` version and make sure that it uses Qt version 5. Alternatively, you can use QtCreator to build it under Qt5.

###Building for Symbian (Qt)

To build for Symbian, you need to first set up your SDK to use Symbian GCC 4.7.3.
See a tutorial [here](http://www.summeli.fi/?p=4220) based on the older GCCE.
Please note: I have only compiled GCC 4.7.3 for 64-bit Linux. If you require a different
host, please ask kindly or build from source I provided with build script included.

You will need to add the following to Symbian\tools\sbs\lib\config\variants.xml:

```
    <var name="gcce4_7_3" extends="gcce_base">
      <env name="SBS_GCCE473BIN" type="toolchainpath" />
      <set name="GCCEBIN" value="$(SBS_GCCE473BIN)" />
      <set name="GCCECC" value="$(GCCEBIN)/arm-none-symbianelf-g++$(DOTEXE)" type="tool" versionCommand="$(GCCECC) -dumpversion" versionResult="4.7.3"/>
      <set name="RUNTIME_LIBS_LIST" value="drtaeabi.dso dfpaeabi.dso"/>
      <set name="PLATMACROS.VAR" value="GCCE_4 GCCE_4_7"/>
      <set name="ARMMACROS.VAR" value="__GCCE_4__ __GCCE_4_7__"/>
      <set name="LINKER_DEFAULT_LIBS" value="-lsupc++ -lgcc -lgcc_eh"/>
      <set name="PLATMACROS.CONFIG" value="ARMV6"/>
      <set name="ARMMACROS.CONFIG" value="__MARM_ARMV6__ __ARMV6__"/>
      <set name="LINKER_GROUP_END_OPTION" value="-Wl,--end-group"/>
      <set name="LINKER_GROUP_START_OPTION" value="-Wl,--start-group"/>
      <set name="CC.ARMV5" value="-march=armv6"/>
      <set name="CC.SOFTVFP_MAYBE_VFPV2" value="softfp"/>
    </var>
```

Then simply compile the PPSSPPQt.pro with `qmake` from the SDK or the included QtCreator.

### CMake (Other platforms)

PPSSPP currently uses CMake on platforms that do not have Qt installed
and wish to target SDL or native (iOS/Android/Blackberry) frontends.
In order to build for most systems, create a build directory and run:

    cmake path/to/ppsspp
    make

You can specify the -G parameter to cmake to choose a generator.
The `NMake Makefiles`, `Visual Studio 11` (projects + sln),
`GNU Makefiles` and `Unix Makefiles` generators have been tested.

Alternatively, run `b.sh`, on Linux, which will create the directory for you.
If you are on Windows, you will need GNU and CMake to run the bash scripts.

###Building for Android (CMake)

This is not recommended and may not be maintained.
Please use the method mentioned earlier.

To build for Android using CMake, first you must set the ANDROID\_NDK environment
variable to point to the path of your NDK install. This is done on
windows cmd with `set ANDROID_NDK=X:\...`, on bourne shells with
`export ANDROID_NDK=/path/to/ndk`, and on C shells with
`setenv ANDROID_NDK /path/to/ndk`.

Then run the script:

    ./b.sh --android

After this completes successfully, it will have created the needed .so files in
path/to/ppsspp/android/libs/armeabi-v7a. You can now use the build.xml
in the android/ dir to build the final executable, or import the android/
folder as an existing project in Eclipse.

Note that Eclipse won't notice if you have made changes to the C++ code.
Introduce a meaningless change to a random .java file such as a whitespace
to get Eclipse to rebuild the project.

Also note that the `Visual Studio` generators aren't compatible with compilers
other than Microsoft's, but `NMake Makefiles` works fine.

###Building for OS X (Karen/angelXwind's method)

    cd /path/to/ppsspp/
    git pull
    git submodule update --init
    git submodule update
    mkdir /path/to/ppsspp/build-osx-fat/
    cd /path/to/ppsspp/build-osx-fat/
    cmake /path/to/ppsspp/
    make

The PPSSPPSDL binary will be in /path/to/ppsspp/build-osx-fat/ along with another folder, assets/.

Please note that SDL is **NOT** statically linked. Anyone who attempts to execute this binary must also have SDL installed on their system, perhaps through [Homebrew](http://brew.sh/) as explained above in the Prerequisites.

###Building for iOS (Karen/angelXwind's method)

    cd /path/to/ppsspp/
    git pull
    git submodule update --init
    git submodule update
    mkdir /path/to/ppsspp/build-ios-fat/
    cd /path/to/ppsspp/build-ios-fat/
    cmake -DCMAKE_TOOLCHAIN_FILE=/path/to/ppsspp/ios/ios.toolchain.cmake -GXcode /path/to/ppsspp/
    xcodebuild -configuration Release

The PPSSPP.app bundle will be in /path/to/ppsspp/build-ios-fat/Release-iphoneos/PPSSPP.app.

You may then scp or afc it to /Applications/ and launch PPSSPP.

If this is your first time installing PPSSPP to your iOS device, you may need to run `uicache` as mobile in a terminal session to rebuild the SpringBoard UICache, or simply reboot.

###Building for iOS (unknown's method)

    rm -rf build-ios
    mkdir build-ios
    cd build-ios
    cmake -DCMAKE_TOOLCHAIN_FILE=../ios/ios.toolchain.cmake
    open *.xcodeproj

Then just use Xcode to build and run. See https://github.com/hrydgard/ppsspp/issues/5441 for some troubleshooting information.

###Building for iOS (CMake)

Run the script:

    ./b.sh --ios

Then open the generated project in Xcode.

For more information, see: http://code.google.com/p/ios-cmake/wiki/HowTo

###Building for Blackberry (CMake)

To set up your environment for cross-compiling you must use:

    source ~/bbndk/bbndk-env.sh

Finally, you are ready to compile. Run the script:

    ./b.sh

Note: If your SDK doesn't come with GCC 4.8.2, you'll need to update the SDK.
If your SDK defaults to GCC 4.6.3 instead, you'll need to ensure that PPSSPP uses gcc-4.8.

[ppsspp-repo]: <https://github.com/hrydgard/ppsspp>
    "https://github.com/hrydgard/ppsspp"
[ppsspp-devel]: <http://www.ppsspp.org/development.html>
    "http://www.ppsspp.org/development.html"
[qt-creator]: <http://qt-project.org/downloads>
    "http://qt-project.org/downloads"
[blackberry-ndk]: <http://developer.blackberry.com/native>
    "http://developer.blackberry.com/native"
[symbian-gcc]: <http://www.github.com/xsacha/SymbianGCC/releases/>
    "http://www.github.com/xsacha/SymbianGCC/releases/"


###Building For Linux (Clang 3.4)

In order to build it under Clang environment, you will need `clang-3.4` packages from the repository and install it. Then, you will need to run the command to locate where is `bits/c++config.h`:

    locate bits/c++config.h
Usually, the `c++config.h` located at `/usr/include/<arch>/c++/<version>/bits` depending kinds of machine and installation. After located the `c++config.h` and other header file components, simply copy the `c++config.h` and other header files to `/usr/include/c++/<version>/bits` and placed it into the location in order to make Clang building the project without problems.

Clang works perfectly with Cmake build method, so you might need to do something before building it is run the command to set the Clang as the working compiler before building it via Cmake method:

    export CC=clang
    export CXX=clang++

You can also put these command into `.bashrc` file to make it as a default compiler. 