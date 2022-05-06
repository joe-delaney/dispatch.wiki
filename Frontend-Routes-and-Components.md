## When logged out
* `/` -  Logged out splash Page
    * Nav bar with log in and sign up buttons
    * Splash Page components with Slack information and images
* `/login`
    * Login form
* `/signup`
    * Signup form

## When logged in
* `/` - Logged in splash page
* `/user-dashboard` - User Main View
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
* `/user-dashboard/channels/:channelId`
    * Message feed will have message items for each message sent in this channel
* `/user-dashboard/channels`
    * List of all channels for the user to choose to subscribe to
* `/user-dashboard/groups/:groupId`
    * Message feed will have message items for each message sent in this group
* `/user-dashboard/users/:userId`
    * Used to display user information to the right of the main message feed
    * This route will be nested under the current route when visited
* `/user-dashboard/browse-channels`
    * Channels index where user can join and leave channels
* `/user-dashboard/all-dms`
    * Direct message / group message index where user can see all DMs currently subscribed to
* `/user-dashboard/new-message`
    * User will be able to start a new direct message, group message, or enter a channel's show page




