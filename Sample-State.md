```js
{
    entities: {
        users: {
            5: {
                id: 5,
                email: "joe@test.com",
                display_name: "Joe",
                title: "Software Engineer",
                status: "coding"
            },
            6: {
                id: 6,
                email: "tom@test.com",
                display_name: "Tom"
            },
            7: {
                id: 7,
                    email: "mike@test.com",
                    display_name: "Mike"
            },
            8: {
                id: 8,
                email: "shannon@test.com",
                display_name: "Shannon"
            }
        },
        messages: {
            2: {
                id: 2,
                text: "Hi everyone",
                author_id: 6,
                messagable_id: 5,
                messagable_type: "Channel"
            },
            3: {
                id: 3,
                text: "Howdy",
                author_id: 5,
                messagable_id: 5,
                messagable_type: "Channel"
            }, 
            7: {
                id: 7,
                text: "How are you doing?",
                author_id: 8,
                messagable_id: 5,
                messagable_type: "Channel"
            }

        },
        channels: {
            5: {
                id: 5,
                creator_id: 6,
                name: "General",
                topic: "General info and announcements",
                description: "Open to anyone"
            }, 
            9: {
                id: 9,
                creator_id: 5,
                name: "Trivia"
            }
        },
        groups: {
            3: {
                id: 3
            }, 
            11: {
                id: 11
            },
            12: {
                id: 12
            }
        }, 
        subscriptions: {
            3: {
                id: 3,
                subscriber_id: 5,
                subscribable_id: 5,
                subscribable_type: "Channel"
            },
            9: {
                id: 9,
                subscriber_id: 6,
                subscribable_id: 5,
                subscribable_type: "Channel"
            },
            12: {
                id: 12,
                subscriber_id: 7,
                subscribable_id: 5,
                subscribable_type: "Channel"
            },
            14: {
                id: 14,
                subscriber_id: 8,
                subscribable_id: 5,
                subscribable_type: "Channel"
            }
        }
    },
    ui: {
        modal: "none",  //"profile-detail", "channel-detail", "group-detail"
        currentDisplayId: 5,
        currentDisplayType: "Channel",
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password"],
        message: ["Message cannot be blank"],
        search: ["No users or channels found"]
    }, 
    session: { currentUserId: 5}
}
```
## Details
#### `ui`
* This current display represents the channel or group that the logged in user has selected
* The current display will determine most of the data that is held in state. Therefore,  state will be updated when the current display is changed
* There will be various modals including channel / group subscriber details and user profile details
#### `entities`
* The users included in state will be the current user and any users subscribed to the current display
* The messages included in state will be any messages sent through the current display
* The channels included in state will be any channels that the current user is subscribed to
* The groups included in state will be any groups that the current user is subscribed to
* The subscriptions included in state will be the connection between the users in state and the currently selected channel or group
#### `errors`
* This slice of state will include any errors that need to be rendered to the current user
* Examples include login errors, message errors, or search errors
#### `session`
* This slice of state will be used to keep track of the current session