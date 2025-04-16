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
