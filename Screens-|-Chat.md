![Chat-draft](https://i.imgur.com/DxiEbQj.png)

The main screen of the app, showing the interaction between everyone.

|_ IGNBar: Shows the users name\
|_ IGNButton: Adds a user to the recipients of your message\
|_ AdminOptions: Admin-only button, sends correct header and redirects to sessId/admin\
|_ MessageBar: InputBar that changes the 'message' state\
|_ #tags: A smaller div that gives the message recipient an Id entry\
|_ SubmitButton: Submits the message state, updates firebase, and emits an io event\
|_ ChatTimestamp: A timestamp saved in the chatObj\
|_ ChatSender: The name of the user that sent the message\
|_ ChatMessage: The message sent in the chatObj\
|_ OKButton: Dismisses the chat and removes the socketUser from the recipients array from the chatObj (state and firestore)