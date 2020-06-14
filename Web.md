The web version is at: https://adventures-in.web.app 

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
