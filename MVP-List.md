Slack Chat, a clone of Slack, is a full-stack web application. that allows users to instantly communicate with other users / teams via direct messages, group messages, and channels. 

### 1. Hosting on Heroku (04/21/2022)
### 2. New User Sign up, Existing User Sign in, and Existing User Sign out (04/22/2022, 2 days) -- CRUD
* Users can create a new account, log in to their existing account, and log out
* Users will have an option to use a demo login to try the site without creating an account
* Users will not be able to create, read, update, or destroy messages without logging in
### 3. User Main Page (04/24/2022, 3 days)
* Upon login, users will be taken to their unique main messages screen
* Users will be able to edit their profile information from this page
* Previous messages will be displayed in chronological order in the middle
* The logged in user will be able to create new messages using an input text field at the bottom of the page
* The user main page will include adequate styling and layout
# Action cable and live chat should be implemented at this stage
### 4. Direct Messages (04/25/2022, 2.5 days) -- CRUD
* Logged in users will be able to send messages in real time directly to another user
* This message can only be seen by the sender and the intended recipient
* All direct message threads will be shown in a list on the logged in user's main page
* Logged in users will be able to edit and/or delete messages that they have created
### 5. Group Messages (04/27/2022, 2.5 day) -- CRUD
* Logged in users will be able to send messages in real time directly to a group of users
* Messages can only be sent and viewed by users included in this multi-person direct message
* All group message threads will be shown in a list on the logged in user's main page
* Logged in users will be able to edit and/or delete messages that they have created
### 6. Channels (04/28/2022, 3.5 days) -- CRUD
* Logged in users will be able to subscribe to channels, which are created to serve an intended purpose (i.e. A specific team or interest)
* Only users who choose to subscribe to a channel are able to send messages and view messages of other subscribed users
* Logged in users will be able to create new channels and delete channels that they are the creators of
* Logged in users will be able to edit and/or delete messages that they have created
* All channels that the logged in user is subscribed to will appear in a list on the logged in user's main page
* Logged in users will be able to leave channels they have subscribed to
### 7. Production README (04/30/2022, 0.5 days)

### Bonus Features
#### Message Reactions (1-1.5 days) -- CRUD
* Users will be able to react to other users messages (like, love, thumbs up, etc.)
* The reaction count will be displayed for each message
#### Search (1-2 days)
* Users will be able to search for other users and/or channels
* Users will then be able to select a user or channel from search and message that user or join that channel
#### Custom Input Text Field (1-2 days)
* The message input text field will include custom options like bold text, italic text, code snippets, etc.
* The message composer will support file uploads and shares.
* Users will be able to @ other users to call them out directly in groups or channels
#### Notifications (1 day)
* Users will receive notifications when they receive a new message through a direct message, group message, or channel.