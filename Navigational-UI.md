    Note: Creation of the initial UI was made possible with the help of Microsoft Copilot,
    particularly in regards to creation of and traversal of fragments.

***

**Activity_Main.xml** 

    activity_main.xml designs the basic format of the app. 
    It is a Linear Layout with vertical orientation, meaning subsequent additions are aligned vertically.

    the FrameLayout item is a fragment container, and assists in calling fragments when neccessary 
    (as will be elaborated on in the ActivityMain.kt section).

    The bottom navigation bar pulls from android.material's BottomNavigationView
    - makes use of the res/menu folder.

***

**MainActivity.kt** 

    MainActivity.kt handles the transition of fragments after the user has logged in.

    The MainActivity class extends AppCompatActivity(), a library that assists in making android programs work on older versions.

    The addition of this helped with some crashes I had after implementing features from android.materials. 

    The onCreate function uses AppCompat's variant.

    Any new buttons added to the bottom navigational view need to be accessed under the 
    BottomNavigationView listener, where Fragments are selected when a button ID is recognized as pressed. 
    The listener then replaces the current fragment container with the selected fragment.

***

**Nav Menu Buttons** 

    Creation of buttons and icons for the bottom nav menu is handled in res/menu/bottom_nav_menu.xml.

    Each button item in this file simply reference an access ID, image, and title.
    Functionality for pages associated with buttons should be handled within their own Fragment or .xml file.

***

**Fragments and XML** 

    All navigational buttons are associated with a fragment and an XML file. 

    For the most part, app functionality should be handled within these fragments
    code in MainActivity.kt should call fragments when needed.

    Fragments can handle functionality within their class, or inflate an XML file to perform it's functions.


***

**AndroidManifest.xml**

    AndroidManifest contains few changes from it's initialization on creation of a 
    'Basic Activity' in Android Studio

    A notable 'feature' is that the LoginHostActivity fragment is called before
    MainActivity, as a way of having the login page appear before the main app.


***

**fragment_explore.xml**

    This fragment currently contains eight toggle buttons that represent possible
    filters for the profile viewing algorithm to be used in the people fragment.
    They are currently functional with 1 filter at a time.


***

**fragment_profile.xml**

    This fragment displays some of the user's profile information and allows the information to be edited.
    Information is loaded and saved from the database.
    The add media feature is not complete and is not visible in the live version of the app.