# Items to discuss 

- what is the purpose of the chat app? 
  - just for learning? 
  - for our communication while we continue to work on this and other projects? 
- how shall we communicate the purpose and progress and everything else to other people who may be interested? 

# Notes from Discussions

### Sat 2 May  - Nick, Andrea, David 

- architecture: further discussion on provider + bloc 
  - everyone is reasonably happy with this architecture for now 
  - we will discuss more as we go
- chat bubbles: could be cool, lots to work on in the meantime 
- what do we want the chat to do? 
  - before discussing the architecture of the app, we should have some answers 
- how should we record this stuff? (eg. software requirements, project purpose), how do we take people on the ride? 
  - wiki 
  - design thinking -> elevator pitch etc. 


### Wed 18 Apr  - Nick, Andrea 

- discussed a goal for the chat app to become the software that we use to collaborate and discuss our projects 
  - there is plenty of software out there we can use but it's not clear whether they solve the exact problem we have in the way we would like
  - it is an extremely ambitious goal given we're a small group that doesn't meet very often
  - being an ambitious goal and unlikely to be realised quickly doesn't mean it's not a good goal, eg. a long term goal helps clarify our short term goals 

# Architecture 

We have had several discussions that weren't captured at the time. We agreed on using the provider package for making state accessible throughout the widget tree.  

Recently we've discussed wanting to have business logic outside of the widget tree and how to do that.  I (Nick) am a fan of redux but the common criticisms of being too rigid and requiring excessive boiler plate are not unreasonable imo.  The bloc package is arguably closer to redux than the BLoC pattern, but BLoC pattern + provider may work for us.  So far only Andrea and I have discussed this so this is just an attempt to capture the discussions to date. 

Some useful resources if we go with BLoC pattern: 
- [Didier Boelens: BLoC pattern - Practical Use Cases - YouTube](https://www.youtube.com/watch?v=17sn04WMfYo)
- [Amr Yousef: Implementing Clean Architecture in Flutter using BLoC - YouTube](https://www.youtube.com/watch?v=OaP2zedthLk) 

# Design Inspiration

- [bubble | Flutter Package](https://pub.dev/packages/bubble) 

# Features to Discuss

- Android Bubbles:
  - [Bubbles Tutorial for Android 10: Getting Started | raywenderlich.com](https://www.raywenderlich.com/8220197-bubbles-tutorial-for-android-10-getting-started)

