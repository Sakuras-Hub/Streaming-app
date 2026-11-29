# Sakura's Streaming

Movies, TV shows, and anime browsing and streaming app built with Flutter.
One codebase for **Windows, Linux, Android phones/tablets and Android TV**.

## Get a build: just double-click

| | Windows | Linux |
|---|---|---|
| Desktop app | `Build-Windows-App.bat` | `Build-Linux-App.sh` |
| Android APK (phone, tablet, TV) | `Build-Android-APK.bat` | `Build-Android-APK.sh` |
| Everything | `Build-All.bat` | `Build-All.sh` |

Missing tools are downloaded for you. Read **[README-BUILD.txt](README-BUILD.txt)** first;
details and manual steps are in **[BUILD.md](BUILD.md)**. Or push to GitHub and let
`.github/workflows/build.yml` build everything in the cloud.

## Running a build

* **Windows**: run the installer, or unzip and double-click `sakura.exe`.
* **Linux**: double-click the `.deb` (installs via your software center), or extract the
  `.tar.gz` and run `./install.sh`. "Sakura's Streaming" then appears in your app menu.
* **Android / TV**: install the universal `.apk` (`adb install -r Sakura-<v>-android.apk`).

## Profiles, Kids mode and the parental PIN

Netflix-style profiles: each person gets their own name, picture, watch history and
playback settings. A **Kids profile** is limited to an age (7 / 10 / 13 / 16), hides adult and
scary genres, and shows only titles confirmed suitable. An optional **parental PIN** (4 to 6
digits) is required to leave a Kids profile, open a locked profile or manage profiles.
Details and limits: **[docs/PROFILES.md](docs/PROFILES.md)**.

## My List, folders and Continue Watching

Each profile has its own. Press **My list** on any title's page to save it; saved titles and custom
folders live together on the **Library** tab. New folders are named as they are created, so remote
users can pick a suggested name without a separate rename step. Titles you start appear in **Continue watching** at
the top of Home with a progress bar and time left, move on to **Up next** when an episode ends, and
leave the row when the last episode is finished. Kids profiles only see saved titles their age rules
allow.
Details: **[docs/LIBRARY.md](docs/LIBRARY.md)**.

## Feature list

Everything the app does, in one place: **[FEATURES.md](FEATURES.md)**.

## Project notes

* Version lives in one place: `pubspec.yaml` (`version: x.y.z+build`). Scripts read it.
* App icon source: `assets/icons/sakura_icon.png`. Android images: `python3 tool/generate_icons.py`.
* Developer docs: `docs/`.
