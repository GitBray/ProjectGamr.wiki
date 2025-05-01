(assistance from ChatGPT)

get_feed.php
GET ?user_id=1 (which is TheRealBatman)
Returns a list of users current user hasn’t swiped on
Used to populate the Android App

submit_swipe.php
POST fields: swiper_id, swipee_id, direction
Inserts or updates swipe data in MySQL
Called from the app when user swipes

get_users.php
GET ?user_id=1 (which is TheRealBatman)
Returns: all user profiles except current user
Used for testing and admin viewing

check_and_insert.php
Checks for mutual "like" swipes between users, matches 
are inserted into the match's table.
returns "match" or "no match" 

get_messages.php
Fetches the full chat history between two users, sorted 
chronologically 
returns meesage_id, sender_id, reciever_id, message, timestamp

send_message.php
Inserts a new message between two users into the 'messages' table
returns "success" on a success and "error" on a failure