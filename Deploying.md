# Helpful Tools 

[Making animated GIFs of Flutter apps · flutter/flutter Wiki](https://github.com/flutter/flutter/wiki/Making-animated-GIFs-of-Flutter-apps)  

# Web 

The web app is live at: https://adventures-in-chat.web.app

### Build

```sh
flutter build web -t lib/main_web.dart 
```

- builds to `build/web/`

### Deploy

```sh
firebase deploy --only hosting:adventures-in-chat
```

# Play Store

## Managing the Android App

The app is under the [Enspyr](https://play.google.com/apps/publish/?account=6095168526928626772) Play Store Account. Anyone contributing to the app is welcome to ask for access. Ask [@nickmeinhold](https://github.com/nickmeinhold) or [@jei](https://github.com/Jei). 

# App Store 

## iOS Signing

We are using [match](https://docs.fastlane.tools/actions/match/) to manage Provisioning Profiles and Certificates.

IF you have not already, install fastlane:

```sh
gem install fastlane
```

Install the required Provisioning Profiles and Certificates by entering:

```sh
cd ios
fastlane match development
```


# Cloud Functions 

## Build 

```sh
cd functions
npm run build
```

Depending on your current setup, some steps may fail but the error messages should indicate what needs to done (if not, feel free to file an issue).

# Firebase Backend

Install the [firebase cli](https://firebase.google.com/docs/cli) if you want to make changes to Firestore Security Rules or Cloud Functions. 

## Firestore

#### Security Rules

After making changes to `firestore.rules` you can deploy with

```sh
firebase deploy --only firestore:rules
```

see [Manage and deploy Firebase Security Rules](https://firebase.google.com/docs/rules/manage-deploy)

#### Indexes

After making changes to `firestore.indexes.json` yo can deploy with

```sh
firebase deploy --only firestore:indexes
```

see [Managing indexes  |  Firestore  |  Google Cloud](https://cloud.google.com/firestore/docs/query-data/indexing)

## Cloud Functions

We are using Cloud Functions for Firebase to automatically run backend code in response to events triggered by Firebase Auth, Firestore, Cloud Storage.

The relevant code is in `functions/`

After making changes to `functions/src/index.ts` you can deploy with

```sh
firebase deploy --only functions
```
