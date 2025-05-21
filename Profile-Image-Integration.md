The implementation of full profile image support in the PeopleFragment.kt is to enhance user interaction and personalization within the GAMR app. This includes:

- Default Profile Image Fallback

When a user hasn’t uploaded a custom image, the app displays a default image (default_profile.png) stored in the res/drawable folder.
- Dynamic Image Loading

If the image_url field in the user’s database record is not null, the image is loaded via the Coil image loader and rendered inside the swipeable profile card.
- Seamless Switching

Users can upload or update their profile image through the Profile tab. The changes are reflected instantly on the swiping cards in PeopleFragment without affecting any matching or swipe features.

## How It Works
- Backend 

Uploaded profile images are stored in the backend server.

The image_url column in the users table stores the full URL to the uploaded image.

- Frontend

If image_url is empty or null: shows default_profile.png.

If image_url exists: uses Coil to load and display the image in the swipe card.