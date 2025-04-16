To enhance user authentication, there is a dedicated login and registration flow using Kotlin Fragments. This flow is encapsulated within a new LoginHostActivity, which serves as the app's entry point. 

The login page has utilized Android's Navigation Component to manage transitions between LoginMainFragment, LoginFragment, and RegisterFragment and it is also ensured that upon successful login or registration, users are redirected to the existing MainActivity, preserving the original app structure. 
The login page has maintained clear separation between the authentication flow and main application, facilitating easier maintenance and scalability.

***
### Collaboration Highlights
*  Integrated the new login flow without altering existing functionalities, ensuring compatibility with the pre-existing codebase.
*  Collaborated effectively by merging our AndroidManifest.xml configurations, setting LoginHostActivity as the launcher activity while retaining MainActivity for post-authentication navigation.