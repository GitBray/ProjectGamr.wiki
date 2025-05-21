This is how the Push Notification feature works in the GAMR Android app using [Pushy](https://pushy.me/). Notifications are triggered when:

- A user swipes right ("likes") another user

## Overview

- Technology Used: Pushy Android SDK + PHP Backend
- Backend Language: PHP (XAMPP environment)
- Database: MySQL (gamr)
- Front-end: Kotlin with Android Studio

## How It Works

The push notification system in the GAMR app uses the Pushy SDK to alert users when important social interactions occur. When a user logs in, the app registers the device with Pushy and stores the generated device_token in the backend database. This token allows the server to identify which device should receive a notification. If a user swipes right (likes) on another user, the app sends this action to the backend via submit_swipe.php, which then triggers a notification to the liked user saying "Someone liked you!"
