# Flutter Multimedia Explorer

A mobile Flutter learning app for choosing photos/videos and browsing local audio, with separate screens for each media type.

## Features in the source

- Select a photo from the gallery or camera.
- Select/capture a video and open a player.
- Scan local storage for MP3 files and control playback.
- Navigate between media screens from a colorful home menu.

## Development setup

This is a **legacy, pre-null-safety Flutter project**. [pubspec.yaml](pubspec.yaml) requires Dart `>=2.7.0 <3.0.0` and pins older media/storage plugins. It will need a compatible older Flutter SDK or a code/dependency migration before use with current Dart 3 tooling.

After choosing a compatible SDK and configuring an Android test device/emulator:

```bash
flutter pub get
flutter devices
flutter run -t lib/main.dart
```

The repository includes Android/iOS folders, but the audio implementation uses mobile filesystem/storage behavior; cross-platform support is not established by the presence of a platform folder alone.

## Example walkthrough

1. Open the photo screen and choose a disposable image from the gallery.
2. Open the video screen and select a small local test video.
3. Open the music screen, grant the requested storage permission and scan for MP3 files.
4. Tap an audio item to play/pause.

Use a test device and grant camera/storage permissions when needed. Modern Android storage restrictions may require changes to the older plugin/code assumptions.

## Source map

- [main.dart](lib/main.dart) and [Makeyourchoice.dart](lib/Makeyourchoice.dart): entry point and menu.
- [Photo_Page.dart](lib/Photo_Page.dart): photos.
- [Video_Page.dart](lib/Video_Page.dart): video.
- [Music_Page.dart](lib/Music_Page.dart): storage scanning and audio.

No application screenshot gallery is included; generated build-cache images and launcher icons are not project screenshots.
