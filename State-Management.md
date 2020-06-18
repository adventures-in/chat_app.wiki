# Selecting a Solution 

## Terms 

There are various terms used, sometimes interchangeably. 

Some examples are: 
- ephemeral and app: 
  - [Differentiate between ephemeral state and app state - Flutter](https://flutter.dev/docs/development/data-and-backend/state-mgmt/ephemeral-vs-app) 
- local and global: local being inside a widget and globally being accessible to many/all widgets 
  - [Let me help you to understand and choose a state management solution for your app](https://medium.com/flutter-community/let-me-help-you-to-understand-and-choose-a-state-management-solution-for-your-app-9ffeac834ee3)
  - [Flutter State Management Guide](https://fireship.io/lessons/flutter-state-management-guide/)


## 3 levels

Most articles/discussions have a local/global or ephemeral/app level state separation - I propose we also keep in mind the 'remote' state so we would have: 

1. firestore/storage (remote) 
2. services (global) 
3. widget (local) 

Currently we use the DatabaseService to have state streamed directly from the remote state into local state (although we also use a ViewModel and Provider to have a semi-local/semi-global state. 

## Nick's Proposal 

- let's keep a global state in the database service and allow widgets to get a viewmodel from the service 
- we then have remote -> global -> local which would seem to make more sense 

### Use cases for global state 

#### Leave a conversation 

EDIT: actually this works just fine with our remote -> semi-local/semi-global state 

Description 
- user dismisses a conversation tiles to leave a conversation 
- a database call is made to add the `leave` entry 
- cloud function triggers on db entry and updates conversation summary 
- firestore update -> service receives update from stream -> provider updates widget 

#### Issue 
- exception is thrown because widget has been dismissed but is still in widget tree due to state not being updated yet 

#### 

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