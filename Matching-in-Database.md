**PHP and Logic**

***

For the 5/15/25 Commits, be sure to download the updated submit_swipe.php and the new get_matches.php

get_matches.php does as you may expect, grabs matches from the 'match' table that are associated with the requested userid. 

submit_swipe.php now handles the check as to whether the current user has swiped right on the associated user

The php, for any right swipe, will check if the receiving user also swiped right.
The body will output "Match created". This will be used in PeopleFragment to communicate the match.

If both users swiped right on each other, the match will be added to our matches table, with a 'key' in the database. This key is made of the format {lower_user_id}_{higher_user_id}.

** PeopleFragment.kt **

***

The logic for determining and storing matches is handled almost entirely in the php.

The logic for displaying the match, is handled in PeopleFragment

As of the current commit, under handleSwipe(), a line has been added to check if the output was "Match created". If the output is correct, a "Toast" icon will inform the user that they have matched with another. 

Work is currently underway for a card that will redirect users to their match if they so choose, and is nearly finished (subsequently this section will be changed to reflect that)

** MatchListFragment.kt **

***

Access of the backend is handled in the loadMatches() function within MatchListFragment.kt

It first begins with some basic error detection, if an current userID can't be grabbed, it is set to -1, and the call will not be made.

A single dummy match is included for visual and testing purposes, it is entitled "GamrDev" and should show up at the bottom of a user's list. 

In loadMatches() the call is made to retrofit to the get_matches.php file, 
the userid's are pulled and communicated with MatchAdapter() to insert their actual data into cards.  
