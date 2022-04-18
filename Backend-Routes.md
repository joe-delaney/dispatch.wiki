## HTML
* `GET /` - `StaticPagesController#root`

## Users
* `GET /` - `/api/users` - Used for user search feature
* `POST /` - `/api/users` - Used for user sign up
* `GET /` - `/api/users/:id` - Used to get current user info, including all subscribed channels and groups

## Session
* `POST /` - `/api/session` - Used for user log in
* `DELETE /` - `/api/session` - Used for user log out

## Channels
* `GET /` - `/api/channels` - Used for channel search feature
* `GET /` - `/api/channels/:id` - Used to get current channel info, including all messages sent in channel

## Groups