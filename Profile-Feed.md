    Note: Microsoft Copilot contributed to the creation of swipe functionality.

**Profile Feed Screen**

    The feed screen is made up of a column that contains a box for the swipeable profile 
    card, and a row container for the 'like' and 'dislike' buttons.

    The ProfileFeedScreen() Composable communicates with the SQL database to fetch 
    accounts and insert them into profile cards.

    The use of this database allows for the app to remember what profiles have 
    already been swiped on by the current user, only presenting untouched profiles to the user when they revisit the feed screen

    As of Sprint 1, Users are called one-by-one from the database, without any 
    matching algorithm

***

**handleSwipe**

    The handleSwipe function communicates a user's choice on a profile with the 
    database, and logs the choice, accessible in logcat

***

**Swipeable Profile Card**

    Handles swiping functionality by tracking touch with pointerInput and having a LaunchedEffect perform an animation and call onSwipe to communicate 
    the user's choice when a certain 'offset' is achieved.

    Is made up of a Box containing a ProfileCard Composable. 

***

**Profile Card**

    The ProfileCard Composable stores the actual information of the card to be presented.


***

**LocalUser**

    The backend user data is converted to an item called LocalUser for use in profile cards. 

 

