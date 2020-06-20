# Selecting a Solution 

## Terms 

There are various terms used for the different 'kinds' of state, sometimes interchangeably. 

Some examples are: 
- ephemeral and app: 
  - [Differentiate between ephemeral state and app state - Flutter](https://flutter.dev/docs/development/data-and-backend/state-mgmt/ephemeral-vs-app) 
- local and global: local being inside a widget and globally being accessible to many/all widgets 
  - [Let me help you to understand and choose a state management solution for your app](https://medium.com/flutter-community/let-me-help-you-to-understand-and-choose-a-state-management-solution-for-your-app-9ffeac834ee3)
  - [Flutter State Management Guide](https://fireship.io/lessons/flutter-state-management-guide/)

# Nick's proposal 

## 3 levels

Most articles/discussions have a local/global or ephemeral/app level state separation - I propose we use the term 'inherited state' for app/global state and also keep in mind the 'remote' state (eg. firestore) so we would have: 

1. remote (in our case firestore/storage)
2. inherited (in our case the services that are made accessible via Providers)
3. ephemeral (the state inside the widgets)

Currently we have services stream directly from the remote state into a combination of ephemeral (widget state) and inherited (viewmodel) state .

## Single source of truth 

- let's keep state in the database service and allow widgets to get a stream from the service 
- we then have control of the inherited state via the service 
- this effectively just moves the viewmodels inside the service, creating more of a singe source of truth 

# Use cases that have more complex interactions with state 

## Leave a conversation 

Description 
- user dismisses a conversation tiles to leave a conversation 
- a database call is made to add the `leave` entry 
- cloud function triggers on db entry and updates conversation summary 
- firestore update -> service receives update from stream -> provider updates widget 

## Issue 
- exception is thrown because widget has been dismissed but is still in widget tree due to state not being updated yet 

# Notes from Planning Page 

## Discussions

### Sat 2 May  - Nick, Andrea, David 

- architecture: further discussion on provider + bloc 
  - everyone is reasonably happy with this architecture for now 
  - we will discuss more as we go

## Previous (prior to May 2)  

We have had several discussions that weren't captured at the time. We agreed on using the provider package for making state accessible throughout the widget tree.  

Recently we've discussed wanting to have business logic outside of the widget tree and how to do that.  I (Nick) am a fan of redux but the common criticisms of being too rigid and requiring excessive boiler plate are not unreasonable imo.  The bloc package is arguably closer to redux than the BLoC pattern, but BLoC pattern + provider may work for us.  So far only Andrea and I have discussed this so this is just an attempt to capture the discussions to date. 

# Resources 

## Comparing Options 
- [List of state management approaches - Flutter](https://flutter.dev/docs/development/data-and-backend/state-mgmt/options)
- [Flutter State Management Guide](https://fireship.io/lessons/flutter-state-management-guide/) 

## BLoC pattern 
- [Didier Boelens: BLoC pattern - Practical Use Cases - YouTube](https://www.youtube.com/watch?v=17sn04WMfYo)
- [Amr Yousef: Implementing Clean Architecture in Flutter using BLoC - YouTube](https://www.youtube.com/watch?v=OaP2zedthLk) 
- [BLoC (Local & Global) State Management with Flutter](https://medium.com/@abdulmuaz_ssp/bloc-local-global-state-management-with-flutter-e8e443b135f8) 

## Provider 
- [State Management With Provider | raywenderlich.com](https://www.raywenderlich.com/6373413-state-management-with-provider#toc-anchor-008)

## Redux 
- [Understanding Global State in Flutter Using Redux - Mohammad Azam - Medium](https://medium.com/@azamsharp/understanding-global-state-in-flutter-using-redux-2017b7646574) 