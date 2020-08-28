# Integration Tests 

## Running the emulators 

```sh
firebase emulators:start --import=test/data
```

The [Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite) lets the app to connect to a local, emulated version of the Firestore and Cloud Functions, so that you can prototype and test without affecting the live Firestore, and restart from the default data at any time.

With the [Firebase CLI](https://firebase.google.com/docs/cli?hl=pl) installed, start the emulators with: 

```sh
firebase emulators:start --import=test/data
```

The app needs to be run with the alternative entry point `lib/main_local.dart` 
- already set as a VSCode launch option 
- if someone could add a note on how to do this with AS that would be awesome 

If you want your changes become the new default, in another terminal enter:

```sh
firebase emulators:export ./test/data
```

Notes: 
- Any service that is not emulated (eg. Auth, Storage) uses the live version 

# References 

## Flutter - Official Documentation

[Testing Flutter apps - Flutter](https://flutter.dev/docs/testing)

- Unit Tests: Recipes
  - [An introduction to unit testing - Flutter](https://flutter.dev/docs/cookbook/testing/unit/introduction) 
  - [Mock dependencies using Mockito - Flutter](https://flutter.dev/docs/cookbook/testing/unit/mocking) 
- Widget Tests: Recipes
  - [An introduction to widget testing - Flutter](https://flutter.dev/docs/cookbook/testing/widget/introduction)
  - [Find widgets - Flutter](https://flutter.dev/docs/cookbook/testing/widget/finders) 
  - [Tap, drag, and enter text - Flutter](https://flutter.dev/docs/cookbook/testing/widget/tap-drag) 
- Integration Tests: Recipes
  - [An introduction to integration testing - Flutter](https://flutter.dev/docs/cookbook/testing/integration/introduction) 
  - [Handle scrolling - Flutter](https://flutter.dev/docs/cookbook/testing/integration/scrolling) 
  - [Performance profiling - Flutter](https://flutter.dev/docs/cookbook/testing/integration/profiling) 

### Flutter Libs 

- [flutter_test library - Dart API](https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html) 
- [flutter_driver library - Dart API](https://api.flutter.dev/flutter/flutter_driver/flutter_driver-library.html) 

## Dart 

[Dart testing | Dart](https://dart.dev/guides/testing)

### Packages 

- [test | Dart Package](https://pub.dev/packages/test) 
- [mockito | Dart Package](https://pub.dev/packages/mockito) 
