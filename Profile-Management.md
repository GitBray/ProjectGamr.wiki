# Profile Management Page
The ProfileFragment in the Gamr app allows users to edit and manage their profile, similar to how Tinder handles user customization. It supports real-time data updates to a MySQL database using a PHP backend and is designed to be intuitive and responsive.

## Key Features
- Upload Profile Picture

Users can upload a profile picture from their device. The image is sent via Retrofit to the backend and stored in the server's uploads directory. Previous images are automatically replaced to prevent storage bloat.
- Editable Profile Fields

Includes bio, Discord username, Instagram username, and a dropdown to select preferred play style.
- Save and Discard Controls

Save button sends the updated data to the server immediately whereas Discard button reloads the most recent saved data from the server, undoing any unsaved changes.

## UI Implementation
The layout is structured with a ScrollView and a vertical LinearLayout, containing:

- An ImageView for displaying the selected profile pictur,e
- A "Select Image" button for triggering file picker,
- A Spinner for play style,
- Three EditText fields for bio and social usernames,
- Save and Discard buttons centered at the bottom.

## Backend and Database
- update_file.php handles both image upload and text field updates.
- Uploaded images are renamed, saved, and any existing image is removed from the server.
- User data is stored in the users table, with these relevant fields: bio, discord, instagram, playing_style, image_url. 
