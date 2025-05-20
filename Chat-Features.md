**Database Logic**

As of Sprint 3, chat is fully implemented into the database. The send_message and get_messages php files handle the logic of communication.

For the small scale of our app, it is sufficient that we have a single table holding all messages.
In the message window, a user will pull all messages from this table that involve both their userID and the userId of the clicked user (communicated using Bundle)

A timestamp is grabbed each time a message is sent, and displayed with the message as well as communicated with the database.
The output of get_messages.php is sorted by timestamp, displaying the messages in the proper chronological order.

***

**Match List Fragment**

ChatFragment.kt has been replaced in ActivityMain.kt with MatchListFragment.kt

MatchListFragment.kt accesses the User class information associated with a match, binds this information to item_match.xml, and inflates fragment_match_list.xml to display a scrollable list of match cards.

On a click, a call to the Chat Window Fragment will be made with the match's user ID passed as an argument.

the MatchAdapter class within handles the binding of this information 

***

**Chat Window Fragment**


ChatWindowFragment.kt uses 'Bundle' to create a new instance of itself when given a new userID as a key. 

Formatting is handled in fragment_chat_window.xml, which is inflated on creation of the fragment view.
Before the chats, a Toolbar displays the current user that is being chatted with. 
Chat messages are made up of a ScrollView, with each instance of a message being displayed in bubble items.



On a click of the send button, three parameters are sent to the database.
1. The message contents
2. The sender and user id
3. A timestamp of when the button was pressed

addMessage() serves the purpose of displaying messages pulled from the database.
addMessage() is called when a message is sent, to display the newest message

***

**item_match.xml**

item_match.xml uses a MaterialCardView to create a card displaying a match's username, favorite game, and gameplay style.

This XML simply creates the object to later be inserted into the fragment_match_list.xml container.

This data is communicated by the MatchAdapter in MatchListFragment.kt

***

**fragment_match_list.xml** 

This XML simply defines a RecyclerView layout, a type of layout meant to be more efficient for long scrollable screens; such as the match list of a popular user.

This is used as a container for instances of item_match.xml

***

**fragment_chat_window.xml**

The ScrollView container for chat messages is defined in this XML alongside a text input field and button for sending.

Functionality for any of these should be handled in ChatWindowFragment.kt, where currently the XML is used in the onCreateView method to inflate the layout, and communicate the text field with addMessage() on the click of the send button.

***







