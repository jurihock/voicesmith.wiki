## Software dependencies to acquire

Fundamental development kits:

* [Oracle JDK 6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Android SDK](http://developer.android.com/sdk/index.html)
* [Android NDK](http://developer.android.com/tools/sdk/ndk/index.html)

Optional command line tools:

* [GNU Make](http://www.gnu.org/software/make) (try [Cygwin](http://www.cygwin.com) or similar on Microsoft Windows)
* [Apache Ant](http://ant.apache.org/)

An IDE of your choice:

* [Eclipse](http://www.eclipse.org) 3.6.2 (Helios) or greater with [JDT](http://www.eclipse.org/jdt) plugin
* [IntelliJ IDEA](http://www.jetbrains.com/idea) community or ultimate edition

Specific Linux dependencies:

* GNU C Library 2.7 or greater
* Some additional 32-bit libraries on 64-bit systems

## Basic development tools installation

Choose a root directory for development tools, e.g. `~/android`. It is important to have write permissions in this directory!

Extract the Java and Android stuff in corresponding child directories like `jdk`, `sdk` and `ndk`.

Put IDE files into `eclipse` or `idea` child directory.

Create a shell environment profile:

```
ANDROID_HOME=~/android
export JAVA_HOME=$ANDROID_HOME/jdk
export ANDROID_SDK_HOME=$ANDROID_HOME/sdk
export ANDROID_NDK_ROOT=$ANDROID_HOME/ndk
export PATH=$PATH:$JAVA_HOME/bin:$ANDROID_SDK_HOME/tools:$ANDROID_SDK_HOME/platform-tools:$ANDROID_NDK_ROOT
```

Call this profile before executing development tools.

Lauch the Android SDK manager `android` and install at least:

* Android SDK tools
* Android SDK Platform-tools
* Android SDK Build-tools
* Android 2.2 (API 8) / SDK Platform

Lauch the prefered IDE, install missing plugins like JDT, configure it for specific needs.

