# Git

## iOS

Sometimes commits are fighting over Podfile.lock checksums.
- [Why does my team's Podfile.lock Podspec checksums change? - Artsy Engineering](https://artsy.github.io/blog/2016/05/03/podspec-checksums/)

Apple Sign In throws error on simulators 
- [ErrorCode=-7034 "Sign in with App… | Apple Developer Forums](https://developer.apple.com/forums/thread/656932?page=2)

# Dev Environment 

## iOS  

### Slow iOS Builds 

[[cloud_firestore] Xcode build extremely slow · Issue #349 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/349)

### ios

## Installing Fastlane 

### Mac 

If you have any trouble installing or using fastlane, try 
[comment](https://github.com/fastlane/fastlane/issues/15183#issuecomment-526746222) 

## Code signing with Match 

### Provisioning profile "blah" doesn't include signing certificate "blahblah"

This can be due to the provisioning profile selected in the "General tab", not containing the signing certificate selected in the "Build settings" -> "Code Signing Identity": 
[Xcode 10.1 : Provisioning profile signing certificate error > This is a classic issue](https://stackoverflow.com/a/55003148/1992736) 

We can edit a Provisioning Profile to include a particular Certificate: 
[Certificates, Identifiers & Profiles - Apple Developer](https://developer.apple.com/account/resources/profiles/list)

Some info on signing identities: [ios - Xcode - code signing identity automatic? - Stack Overflow](https://stackoverflow.com/questions/24235218/xcode-code-signing-identity-automatic)

- I think this might be specific to my local setup (Nick) due to having two apps that use Distribution certs with the same name 
- for now I am just selecting the correct Development Certificate for the Development Provisioning Profile, the Distribution Certificate for the AppStore Provisioning Profile is not working but I think that is due to the issue described above (2 certs with the same name) 
- if this is a problem for anyone else we can try some things like: 
  - figure out how to stop the certs being generated with the same name 
  - make both apps use a Distribution Profile with the same Distribution Certificate (requires manually editing the Profile, replacing in google storage bucket and will need to be done again after a `match nuke`) 

## Issues 

### Revoked Certificate on fastlane match development/appstore 

If you see: 

> Certificate '...' (stored in your storage) is not available on the Developer Portal
> for the user user@abc.com
> Make sure to use the same user and team every time you run 'match' for this
> Git repository. This might be caused by revoking the certificate on the Dev Portal

You can go to the relevant repo/bucket and delete the mentioned Certificate then run (eg) `fastlane match development`
- more info: 
  - [How to Renew Cert for Fastlane Match | @samwize](https://samwize.com/2019/05/02/how-to-renew-cert-for-fastlane-match/) 
  - [What should I do with fastlane match after certificate revoked?](https://stackoverflow.com/a/37520536/1992736) 
  - [Provisioning profile 'xxxxxxx' is not available on the Developer Portal · Issue #4621 · fastlane/fastlane](https://github.com/fastlane/fastlane/issues/4621)


### Build Resolution

On occasion Flutter iOS will not build. Most cases the following should be enough.

```sh
pod install;
flutter clean;
```

The following is known as the nuclear build resolution and was used fix the build from scratch removing cache. It has worked on occasion earlier though hasn't been required for a while.

``` sh
cd ios/; rm -rf ~/Library/Caches/CocoaPods Pods ~/Library/Developer/Xcode/DerivedData/*; gem install cocoapods --user-install; pod deintegrate; pod setup; pod install;
```

## Misc Tips

Restart vs code after `flutter upgrade`.

The following will change versions to the latest and greatest regardless for whats is currently in the lock file.

```sh
pod update
```

You can be on `stable` channel or `dev` based on your appietite.

```sh
flutter channel dev
flutter upgrade
```

Close and Reopen VS Code after a upgrade to avoid issues
