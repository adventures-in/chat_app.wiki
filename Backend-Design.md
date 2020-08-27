[Database – Firebase console](https://console.firebase.google.com/u/0/project/adventures-in-chat/database/firestore/data~2Fconversations)
- see [Notes on Notation](#notes-on-notation) if the database notation below is new to you

## Structuring the firestore data for chats 

After reviewing [Choose a data structure  |  Firebase](https://firebase.google.com/docs/firestore/manage-data/structure-data) we tentatively came up with the following structure:

### Current Questions for discussion 

Do we want to treat 1 on 1 conversations differently? 
- the main difference being only ever creating one 1 on 1 conversation for any 2 users 
  - we could use the user ids in combination to create a conversation id, such that the conversation id is uniquely determined by the user ids (eg. just combine them in alphabetical order)
- use a random id for group conversations and create a new one each time someone 

If yes, do we want different UI/UX for creating, searching, viewing, etc. 1 on 1 vs. group conversations? 

### Conversations 

`conversations/{conversationId}/messages/{messageId}` 

where each `conversation` document has members: 
- `createdBy`: String 
- `createdOn`: TimeStamp 
- `displayNames`: List of Strings
- `photoURLs`: List of Strings 
- `uids`: List of Strings (used to restrict access to the messages collection)  

The security rules allow 
- any signed in user can create (but not edit or delete) a conversation doc 
- only the participants (stored in the doc as `uids`) can read it (2) 
- see [chat_app/firestore.rules](https://github.com/adventuresin/chat_app/blob/master/firestore.rules)

### Messages 

Each `message` doc has members:
  - `authorId`: String
  - `text`: String
  - `timestamp`: TimeStamp

## User Flows 

There is an issue up to update the designs: [Update designs · Issue #105 · adventuresin/chat_app](https://github.com/adventuresin/chat_app/issues/105) 

The screens in the current designs are: 

<img width="619" alt="Screen Shot 2020-05-03 at 3 51 11 pm" src="https://user-images.githubusercontent.com/1059276/80904196-f461ad00-8d55-11ea-98e5-23429de40d36.png">

In the app we have moved to the main screen being a Conversations Page, with a FAB that navigates to a New Conversation(?) page where the user selects friends to create a conversation, then hits the FAB (that has changed to a tick?) and then is auto-navigated to the Conversation page. 
- when designs are updated I will add the steps here with explanations of what is happneing on the back end 

## Firebase Cloud Function 

See [functions/index.js](https://github.com/adventuresin/chat_app/blob/master/functions/index.js)

When a conversation doc is created, a cloud function triggers and adds a `conversation-item` doc to the user's collection, ie: `users/{userId}/conversation-items`

A `conversation-item` doc has the data needed to display the UI of a conversation item in the user's conversations page (ie. display names and photo urls). 

The members are: 
- `conversationId`: String (used to retrieve the actual conversation as required)
- `displayNames`: List of Strings 
- `photoURLs`: List of Strings 
- `uids`: List of Strings 

## Other Options that have been discussed 

### choose a different structure 

Have a top level `messages` collection that contains all messages 
- not as bad as it might initially seem due to the firestore property that query time depends on the number of docs returned not the collection size 
- there are other issues though like needing to deal with composite indexes and more complex security rules 

## References 

1. [The Firebase Blog: Better Arrays in Cloud Firestore!](https://firebase.googleblog.com/2018/08/better-arrays-in-cloud-firestore.html)
2. [Data validation > Use existing data in Firebase Security Rules | Firebase](https://firebase.google.com/docs/rules/data-validation#use_existing_data_in) 

### Notes on notation  

As an example, we currently we have a collection called `users` and each user has a document in that collection that stores their displayName, email, etc. 

The name of the document is their Firebase User Id.  

The notation we are using comes from the Firebase documentation, where referring to a user's document is done with: `/users/{userId}`.  

### Constraints & Limitations 

Some limitations of the Firestore are: 
- collections can only contain documents, no raw values and no other collections 
