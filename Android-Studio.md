(assistance from (ChatGPT)

PeopleFragment.kt 
Was the fragment this was created in
Loads users from backend with Retrofit
Filters already swiped users
Displays user profiles
Submits swipes to backend

User.kt
Data class matching MySQL’s users table
Used for parsing JSON

RetrofitClient.kt
Configures Retrofit for HTTP API calls
Uses 10.0.2.2 or computer’s local IP address for local testing

ApiService.kt
Defines GET and POST requests to backend 
