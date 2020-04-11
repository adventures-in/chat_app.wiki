# Summary 

We are using the [firebase_messaging](https://pub.dev/packages/firebase_messaging) package

## firebase_messaging 

### Android Configuration 

[flutterfire/packages/firebase_messaging > android integration](https://github.com/FirebaseExtended/flutterfire/tree/master/packages/firebase_messaging#android-integration)

Summary 
- setup using firebase in your Android app if not already done (dependencies, etc. in `build.gradle`) 
- if wanting to handle background messages 
  - add `firebase-messaging` dependency to `build.gradle` 
  - add a Application.java/kt 
  - edit AndroidManifest to use the new Application file 


### iOS Configuration 

### Flutter configuration 

- a function to handle background messages 
- create a firebase_messaging object and configure it with relevant callbacks 
- check for user permissions 

## Resources
- [FCM Push Notifications for Flutter](https://fireship.io/lessons/flutter-push-notifications-fcm-guide/)
- [Configuring APNs with FCM | Firebase](https://firebase.google.com/docs/cloud-messaging/ios/certs) 

# Issues 

Was getting this exception, tried the fix described, of not setting a background message handler on iOS
[No implementation found for method FcmDartService · Issue #1249 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/1249)

Was getting this exception
```sh
E/MethodChannel#plugins.flutter.io/firebase_messaging(21240): java.lang.ClassCastException: io.flutter.app.FlutterPluginRegistry cannot be cast to io.flutter.embedding.engine.FlutterEngine
```
so created a separate FirebaseCloudMessagingPluginRegistrant object as described in [this comment](https://github.com/FirebaseExtended/flutterfire/issues/2223#issuecomment-603858526) 
- that fixed the problem 