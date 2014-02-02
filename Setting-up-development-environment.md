## Software dependencies to acquire

Fundamental development kits:

* [Oracle JDK 6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Android SDK](http://developer.android.com/sdk/index.html)
* [Android NDK](http://developer.android.com/tools/sdk/ndk/index.html)

Optional command line tools:

* [Git](http://www.git-scm.com)
* [GNU Make](http://www.gnu.org/software/make) (try [Cygwin](http://www.cygwin.com) or similar on Microsoft Windows)
* [Apache Ant](http://ant.apache.org/)

An IDE of your choice:

* [Eclipse](http://www.eclipse.org) 3.6.2 (Helios) or greater with [ADT](http://developer.android.com/tools/sdk/eclipse-adt.html) plugin
* [IntelliJ IDEA](http://www.jetbrains.com/idea) community or ultimate edition

Specific Linux dependencies:

* GNU C Library 2.7 or greater
* Some additional 32-bit libraries on 64-bit systems

## Basic installation of development tools

Choose a root directory for development tools, e.g. `~/android`. It is necessary to have write permissions in this directory!

Extract the Java and Android stuff in corresponding child directories like `jdk`, `sdk` and `ndk`.

Put IDE files into `eclipse` or `idea` child directory.

Create a shell environment profile, e.g. `androidrc`:

```
ANDROID_HOME=~/android
export JAVA_HOME=$ANDROID_HOME/jdk
export ANDROID_SDK_HOME=$ANDROID_HOME/sdk
export ANDROID_NDK_ROOT=$ANDROID_HOME/ndk
export PATH=$PATH:$JAVA_HOME/bin:$ANDROID_SDK_HOME/tools:$ANDROID_SDK_HOME/platform-tools:$ANDROID_NDK_ROOT
```

Simply call this profile **every time** before executing development tools.

Lauch the Android SDK manager `android` and install at least:

* Android SDK tools
* Android SDK Platform-tools
* Android SDK Build-tools
* Android **2.2** (**API 8**) / SDK Platform

Lauch the prefered IDE, install missing plugins like ADT, configure it for specific needs.

## Source code preparation

Clone the GitHub repository, e.g. into `~/voicesmith`:

```
git clone --recurse https://github.com/jurihock/voicesmith.git ~/voicesmith
```

In the future pull the latest changes as stated below:

```
cd ~/voicesmith
```
```
git pull && git submodule update --init --recursive
```

Make twice a simple configuration file, which contains the Android SDK path:

```
echo "sdk.dir=~/android/sdk" > ~/voicesmith/voicesmith/local.properties
echo "sdk.dir=~/android/sdk" > ~/voicesmith/greendroid/GreenDroid/local.properties
```

Finally change into working directory and make a test build:

```
cd ~/voicesmith/voicesmith
. ~/android/androidrc
```
```
make build
make release
```

If the build fails, install missing software dependencies.

## IDE project preparation

In addition to the main source files, Voicesmith project contains a separate library for custom GUI controls:

`~/voicesmith/greendroid/GreenDroid`

Read corresponding IDE manual pages, how to handle Android library projects:

* [Managing projects from Eclipse](http://developer.android.com/tools/projects/projects-eclipse.html)
* [Managing projects from IntelliJ IDEA](http://www.jetbrains.com/idea/webhelp/android.html)

Specific IDE project settings are not provided with the source code, except of the Ant build settings.

You're be able to build and debug Voicesmith from the IDE on a [hardware device](http://developer.android.com/tools/device.html). The device emulator doesn't work properly.

Furthermore you need to manually call `make build` again after changing the native code in the `jni` project directory.