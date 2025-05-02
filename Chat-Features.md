**Futureproofing**

As of the end of Sprint 2, Chat has not been fully integrated with the database.
For now, dummy instances of the user class have been hardcoded as matches for testing and demo purposes. 

The state of the code is built with the addition of database communication in mind, with functionality to pull chat history and a user's matches from the User and Message data classes.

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

Currently, a dummy chat history is used to test the display of stored messages.

On a click of the send button, three parameters are sent to addMessage():
1. The message contents
2. A boolean isUserMessage (currently checks if sender is userID 1)
3. A timestamp of when the button was pressed

addMessage() serves the purpose of displaying messages pulled from the database or actively being sent.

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







