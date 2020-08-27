# Helpful Tools 

[Making animated GIFs of Flutter apps · flutter/flutter Wiki](https://github.com/flutter/flutter/wiki/Making-animated-GIFs-of-Flutter-apps)  

# Play Store

## Managing the Android App

The app is under the [Enspyr](https://play.google.com/apps/publish/?account=6095168526928626772) Play Store Account. Anyone contributing to the app is welcome to ask for access. Ask [@nickmeinhold](https://github.com/nickmeinhold) or [@jei](https://github.com/Jei). 

# App Store 

# Cloud Functions 

## Build 

```sh
cd functions
npm run build
```

Depending on your current setup, some steps may fail but the error messages should hopefully indicate what needs to done. 

An example sequence with some extra required commands is (starting from the project directory): 
```sh
cd functions/
npm run build
npm install typescript -g
npm run build
firebase login
npm --version
cd ..
```