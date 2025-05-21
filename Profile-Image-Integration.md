The implementation of full profile image support in the PeopleFragment.kt is to enhance user interaction and personalization within the GAMR app. This includes:

- Default Profile Image Fallback

When a user hasn’t uploaded a custom image, the app displays a default image (default_profile.png) stored in the res/drawable folder.
- Dynamic Image Loading

If the image_url field in the user’s database record is not null, the image is loaded via the Coil image loader and rendered inside the swipeable profile card.
- Seamless Switching

Users can upload or update their profile image through the Profile tab. The changes are reflected instantly on the swiping cards in PeopleFragment without affecting any matching or swipe features.

## How It Works
- Backend 

The uploaded profile image is stored in the server and its URL is saved in the image_url column of the users table.
- Frontend

PeopleFragment.kt checks for the presence of a URL. If absent, it shows default_profile.png. If present, it uses Coil to fetch and display the image.