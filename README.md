# Bubble Pop for iPhone

The iPhone build of Bubble Pop (Godot 4.7.2), exported from the game's source in [tgopinath/bubble-pop](https://github.com/tgopinath/bubble-pop). It's the same game as the Android app: portrait, with touch controls.

The Godot engine library for iOS is about 190 MB, which is over GitHub's file limit. So this repo keeps only the iOS export preset and a build script; the script generates the Xcode project from the source.

## Build
Needs Godot 4.7.2 with its export templates (iOS included) and Xcode.
```
./build-ios.sh            # export and build for iPhone (unsigned)
./build-ios.sh --sim      # build for the iOS Simulator
./build-ios.sh --export   # export only; then open xcode/BubblePop.xcodeproj, pick your team and run it on a device
```
The source is pinned to commit `8461ba65d98937c6a8f51c370286e3a22157534a`; pass `SOURCE_REF=main` to build the latest one.

Bundle id: `com.gopinath.bubblepop`
