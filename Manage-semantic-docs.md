The following Semantic UI components are used in the project.

App - main component handling general layout.

LoginLayout - first screen component. Welcome message. A new username (admin) entry field with submit button.

AdminLayout - follow to screen for the room creator (admin). Component have create room option that triggers random ID room generator. ID field down bellow will have copy option to copy a 12 digit ID link to a clip board. Following link can be sent to the users to invite to join the room. Once link is accessed by another device (user) will join the chat room. Another function is to move/switch to the main chat room for the admin. Remove user (kick the user out of the chat room) is the last element for the admin to use (if the character dies or must leave the chat).

ChatLayout - last component to handle main communication among the users. CLI for guest (users) communication at the bottom of the screen. Options (admin only) leading back to admin screen where the users can be removed from the room. 
Left side of the screen would host the users that joined the room via invite. Each of them would have a select (tick) option next to them. Making it select the user you are sending the message to. The right half of the scree will display the messages from admin or users. 
 