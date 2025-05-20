**Disclaimer**
***
As we continue to learn kotlin and android studio, ChatGPT has proved useful.
It assisted considerably in creation of phps, composable formats, and matchAdapter()

**PHP and Logic**

***

For match logic, be sure to download the updated submit_swipe.php and the new get_matches.php

get_matches.php does as you may expect, grabs matches from the 'match' table that are associated with the requested userid. 

submit_swipe.php now handles the check as to whether the current user has swiped right on the associated user

The php, for any right swipe, will check if the receiving user also swiped right.
The body will output "Match created". This will be used in PeopleFragment to communicate the match.

If both users swiped right on each other, the match will be added to our matches table, with a 'key' in the database. This key is made of the format {lower_user_id}_{higher_user_id}.


**PeopleFragment.kt**

***

The logic for determining and storing matches is handled almost entirely in the php.

The logic for displaying the match, is handled in PeopleFragment

Two instance variables have been added to determine whether a 'match popup' should appear.

under handleSwipe(), a line has been added to check if the output was "Match created". 
When this happens, a Box containing the matched user's name, and 2 buttons will popup.
"Keep Swiping" closes the box, "Chat Now" option will bring you to the ChatWindowFragment, with the matched user passed as the argument.

**MatchListFragment.kt**

***

Access of the backend is handled in the loadMatches() function within MatchListFragment.kt

It first begins with some basic error detection, if an current userID can't be grabbed, it is set to -1, and the call will not be made.
 
In loadMatches() the call is made to retrofit to the get_matches.php file, 
the userid's are pulled and communicated with MatchAdapter() to insert their actual data into cards.  

An instance variable detects whether matches exist, and if they do, they will be shown.
If no matches exist, text stating 'You have not matched with anyone.' will be set to 'visible'. 
 
