Database (MySQL)

users: Stores all user data (name, gamertag, bio, etc)
swipes: Logs every swipe (like/dislike) with a timestamp
region: (future use): Stores user location info
games_played: (future use): Games tied to each user
matches: uses two user ids to make a match and assign its own match id
messages: uses two user ids and makes them into either sender or receiver, then brings message as its own txt and gives it a message id for tracking

Inserts many manmade users for testing

tests if the users exist and swipes working as well as a query that recommends users with the same playstyle for future purposes 

At the bottom, Updates the current_game_genre for genres made and assigns a current game to them. 

Adds to users discord, Instagram, playstyle and image_url to modify user profile

