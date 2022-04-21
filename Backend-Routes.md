## HTML
* `GET /` - `StaticPagesController#root`

## Users
* `GET /` - `/api/users?search=queryString` - Used for user search feature, optional queryString will determine what results come back from api on a search
* `POST /` - `/api/users` - Used for user sign up
* `GET /` - `/api/users/:id` - Used to get current user info, including all subscribed channels and groups
* `PATCH /` - `/api/users/:id` - Used to allow user to edit their information

## Session
* `POST /` - `/api/session` - Used for user log in
* `DELETE /` - `/api/session` - Used for user log out

## Channels
* `GET /` - `/api/channels?search=queryString` - Used for channel search feature, optional queryString will determine what results come back from api on a search
* `GET /` - `/api/channels/:id` - Used to get current channel info, including all messages sent in channel
* `POST /` - `/api/channels` - Used to create a new channel
* `PATCH /` - `/api/channels/:id` - Used to edit channel details
* `DELETE /` - `/api/channels/:id` - Used to allow channel creator to delete channel

## Groups
* `GET /` - `/api/groups/:id` - Used to get current group info, including all messages sent in group
* `POST /` - `/api/groups` - Used to create a new group
* `DELETE /` - `/api/groups/:id` - Used to allow group creator to delete group

## Messages 
* `GET /` - `/api/messages` - Used to get all messages for currently selected channel or group
* `POST /` - `/api/messages` - Used to create a new message
* `PATCH /` - `/api/messages/:id` - Used to edit an existing message (only available for message author)
* `DELETE /` - `api/messages/:id` - Used to allow message creator to delete message

## Subscriptions
* `POST /` - `api/subscriptions` - Used to subscribe a user to a channel or group
* `DELETE /` - `api/subscriptions/:id` - Used to unsubscribe a user from a channel or a group