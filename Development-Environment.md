
## Installing the Firebase CLI 

[Firebase CLI reference](https://firebase.google.com/docs/cli) 

## Building cloud functions 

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

## Running the emulators 

```sh
firebase emulators:start --import=test/data
```
