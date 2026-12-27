# Liquid Glass TV Launcher

An Apple TV inspired, frosted glass home screen for Android TV.

![Home screen](docs/liquid-glass/home.jpg)

![Name prompt](docs/liquid-glass/name.jpg)

## Features

- One scrolling **frosted glass dock** that blurs the wallpaper behind it
- A glass shine and bright rim on every app tile
- A nature wallpaper theme (`themes/liquid-glass-nature`)
- A small iOS style card that asks your name on first launch
- A changing welcome line: "Howdy, Sam", "Welcome, Sam" and more

Tested on a KONKA 2K Android TV (Android 14, 1 GB RAM). Not tested on other sets.

## Install

You need JDK 17, the Android SDK (platform 34) and `adb`, with debugging enabled on the TV.

```sh
cd launcher
./gradlew assembleRelease
adb connect <tv-ip>:5555
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell am start -n com.aarushlohit.tvhome/.MainActivity
```

Apply the theme:

```sh
for f in config.json wallpaper.jpg; do
  adb push themes/liquid-glass-nature/$f /data/local/tmp/$f
  adb shell "content write --uri content://com.aarushlohit.tvhome.theme/$f < /data/local/tmp/$f; rm /data/local/tmp/$f"
done
adb shell am force-stop com.aarushlohit.tvhome
```

To make it the home screen, see [docs/launcher.md](docs/launcher.md).

Change the name later:

```sh
adb shell am start -a android.intent.action.MAIN -c android.intent.category.HOME -n com.aarushlohit.tvhome/.MainActivity --ez ask_name true
```

The frosted blur is made from the bundled wallpaper. If you change the wallpaper, replace
`launcher/app/src/main/res/drawable-nodpi/glass_blur.png` with a blurred copy of the new one.

## Licence

See [LICENSE](LICENSE) and the [wallpaper licence](themes/liquid-glass-nature/CREDITS.md). App names and logos belong to their owners.
This project is not affiliated with Apple.
