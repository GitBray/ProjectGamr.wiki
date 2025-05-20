(assistance from ChatGPT)

get_feed.php
GET ?user_id= (id depends on the account)
Returns a list of users current user hasn’t swiped on
Used to populate the Android App

submit_swipe.php
POST fields: swiper_id, swipee_id, direction
Inserts or updates swipe data in MySQL
On a 'like' checks if the receiving user has also swiped right
Inserts a match key into the database if a match is detected.
Called from the app when user swipes

get_matches.php
grabs all matched users for a given user_id
echos a list of matches to display on MatchListFragment

get_users.php
GET ?user_id=1 (which is TheRealBatman)
Returns: all user profiles except current user
Used for testing and admin viewing

get_messages.php
Fetches the full chat history between two users, sorted 
chronologically 
returns meesage_id, sender_id, reciever_id, message, timestamp

send_message.php
Inserts a new message between two users into the 'messages' table
includes fields of userids, message contents, and timestamp
returns "success" on a success and "error" on a failure

login.php
Accepts a username and password via POST and returns JSON
Ex: { "status": "success", "user_id": 2 }
(2 being the logic for logging in as BananaJoe

register.php
Takes a username, email, and password via POST and returns JSON
Ex: { "status": "success", "user_id": 16 }
(16 used as an extra user_id number)

