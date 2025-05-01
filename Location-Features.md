Note: ChatGPT assisted in the making of location-based information display and sorting.

***

**Permissions**

AndroidManifest.xml contains permission requirements for FINE_LOCATION and COARSE_LOCATION

While fine_location is what is typically accessed, coarse_location is necessary as android uses it as a fallback when fine location permissions are not given.

The permission request should be seen by the end user when they access profile feed for the first time.

***

**Usage**

Location is currently used primarily in PeopleFragment.kt 

It's purpose is to compare the current users location to all members of the database.
 
This allows for the user's distance from another to be displayed on their profile card.
This also allows for the sorting of cards by minimum distance.

***

**User Fields** 

To associate a location with a user, localUser has new parameters:
latitude, longitude, nearestTown, and distanceInMiles.

These values had to be added to the data class LocalUser, the User.ToLocalUser method, as well as the User.kt file. 

User.toLocalUser takes in current location parameters and profile location parameters, and uses helper methods to determine the values to be stored in the nearestTown and distanceInMiles fields.

***

**Location Storage**

The implementation makes use of fusedLocationProviderClient, an android library.

The fetchUserLocation() method requests all necessary permissions before storing the variables currentLatitude and currentLongitude as the user's coordinates.

The use of 'Context' was necessary for use of these permissions in a Fragment. 

***

**Sort by Distance**

Within the ProfileFeedScreen composable, the variable sortedUsers stores the list of users sorted by distance. 

For each user profile, the calculateDistance function is run with the profile coordinates and current user's coordinates as parameters. 
The user is paired with their associated distance, and the distances are then sorted in ascending order.

The profile feed then runs through the sorted list of users.

***

**Get Nearest Town**

An android library called Geocoder is used to determine a set of coordinate's locality and adminArea. Localitys are effectively cities, adminAreas are effectively states.

The function returns "Unknown" if the user's location cannot be accessed.

***

**Calculate Distance**

The calculateDistance function is just a kotlin implementation of a known algorithm that is used for the exact purpose of comparing the distance between two coordinates.

The returned distance is measured in miles.

***

**Location Request Code**

A location permission request code is necessary to access user location
It's current value of '1001' is mostly arbitrary.

***

** Deprecated Functions **
requestPermissions() and getFromLocation() are largely deprecated import functions.

Any changes made in PeopleFragment before a commit will likely result in Android Studio having an issue with the use of these functions.

For our purposes, the app should run fine with the use of them, but they should be changed in the future.

***
