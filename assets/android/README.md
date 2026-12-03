# EchoStream Android launcher icons

Generated from the EchoStream echo mark (a source dot with three signal arcs) on the app's
near-black `#090911` tile, in the brand gradient `#ff4d95 → #9b5cff`.

## Files and where they go

| File | Destination in an Android project |
| --- | --- |
| `ic_launcher-mdpi-48.png` | `app/src/main/res/mipmap-mdpi/ic_launcher.png` |
| `ic_launcher-hdpi-72.png` | `app/src/main/res/mipmap-hdpi/ic_launcher.png` |
| `ic_launcher-xhdpi-96.png` | `app/src/main/res/mipmap-xhdpi/ic_launcher.png` |
| `ic_launcher-xxhdpi-144.png` | `app/src/main/res/mipmap-xxhdpi/ic_launcher.png` |
| `ic_launcher-xxxhdpi-192.png` | `app/src/main/res/mipmap-xxxhdpi/ic_launcher.png` |
| `ic_launcher_round-<density>-<px>.png` | same folders as `ic_launcher_round.png` |
| `ic_launcher_foreground-432.png` | `app/src/main/res/drawable-xxhdpi/ic_launcher_foreground.png` |
| `play-store-icon-512.png` | Play Console listing icon (512×512, no transparency) |

## Adaptive icon (Android 8+)

Add `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background" />
    <foreground android:drawable="@mipmap/ic_launcher_foreground" />
</adaptive-icon>
```

Add `app/src/main/res/values/ic_launcher_background.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="ic_launcher_background">#090911</color>
</resources>
```

The foreground art already sits inside the 66% safe zone, so launcher masks will not clip it.

## Manifest and label

```xml
<application
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:label="EchoStream"
    ... >
```

Also update `app/src/main/res/values/strings.xml` if `app_name` is defined there — it overrides
the label — and the package id if the old name is part of it.

## Status

These are the assets only. The currently distributed APK is a third-party build with no source in
this repository, so its launcher icon and label cannot be changed here: it needs the Android
project plus a build toolchain (`java`, `gradle`, `sdkmanager`) to rebuild and re-sign. Inside the
app, the name, themes and logo come from the website build, which is already EchoStream.
