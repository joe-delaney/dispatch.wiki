## When logged out
* `/` -  Splash Page
    * Nav bar with log in and sign up buttons
    * Splash Page components with Slack information and images
* `/login`
    * Login form
* `signup`
    * Signup form

## When logged in
* `/` - User Main View
    * Top Navigation Bar
        * User icon and info button
        * User / Channel Search bar
    * Left list view
        * Nav bar with compose message button
        * Subscribed channels list with channel list items
        * Subscribed direct message / group list with group list items
    * Main Message Feed
        * Nav bar at top with currently selected channel or group and button to show subscribed members
        * No messages at this path
    * Message Input Field
* `/channels/:channelId`
    * Message feed will have message items for each message sent in this channel
* `/channels`
    * List of all channels for the user to choose to subscribe to
* `/groups/:groupId`
    * Message feed will have message items for each message sent in this group
* `/users/:userId`
    * Used to display user information to the right of the main message feed




