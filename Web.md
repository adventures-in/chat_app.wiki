The web version is at: https://adventures-in-chat.web.app 

Currently we have a separate entry point (`main_web.dart`) that is identical to `main.dart` (ie. just runs the ChatApp widget). 

There are currently two plugins that don't have web support: 
- firebase_messaging
- sign_in_with_apple

Both are 
- behind a check for web (using the `kIsWeb` constant) 
- planning to have web support soon 

We should decide what our strategy will be for having web and mobile versions, ie. do we have a single code base with checks for platform or keep separate entry points and two different versions of some parts of the app. 

Resources: 
- [Flutter: Conditional Compilation for Web - gskinner blog](https://blog.gskinner.com/archives/2020/03/flutter-conditional-compilation-for-web.html) 

## Notes from closed issue, to be organised

Currently we have a separate entry point for web (`lib/main_web.dart`). This was mostly so we could get a build up easily and have an accessible privacy policy.  Having a separate entry point is also a nice way of having different design and behaviour on the web version.  We could of course have a single entry point and add platform checks to get different behaviour, personally I think this is more clunky. 

The web app uses the same `pubspec.yaml` and `Firestore`, `FirebaseAuth`, etc have been setup to build (and should be fine to use in the app).  Anything that's not web compatible we can disregard via conditional compilation: 
[Flutter: Conditional Compilation for Web - gskinner blog](https://blog.gskinner.com/archives/2020/03/flutter-conditional-compilation-for-web.html)
  - probably easier to use [platform](https://pub.dev/packages/platform) than the way they do it 

No web support (not a complete list yet...) 
- Firebase Messaging, see [[firebase_messaging] Add web support · Issue #45300 · flutter/flutter](https://github.com/flutter/flutter/issues/45300)
- ~~flutter_facebook_login (there is an issue up to replace facebook with apple sign in)~~ (EDIT: removed plugin) 
- ~~[apple_sign_in | Flutter Package](https://pub.dev/packages/apple_sign_in)~~ (EDIT: replaced with sign_in_with_apple) 

If we want to write a web plugin in place of one that doesn't support web: 
- [How to Write a Flutter Web Plugin - Flutter - Medium](https://medium.com/flutter/how-to-write-a-flutter-web-plugin-5e26c689ea1) 
- [How To Write a Flutter Web Plugin: Part 2 - Flutter - Medium](https://medium.com/flutter/how-to-write-a-flutter-web-plugin-part-2-afdddb69ece6) 

If you are interested, [Web Plugins](https://github.com/flutter/flutter/projects/69) tracks the progress of web support for all the firebase plugins. 