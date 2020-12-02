```javascript 
{
    entities: {

        user: {
            1: {
                id: 1,
                username: 'Seven Lions',
                profilePicture: 'profileURl',
                profileBanner: 'bannerURL',
                tracks: 7,
            },
        },

        userFollowers: {
            1: {
                id: 1,
                userId: 1,
                followerId: 2
            },
            2: {
                id: 2,
                userId: 1,
                followerId: 3
            }
        },

        songs: {
            1: {
                id: 1,
                title: 'After Dark',
                user_id: 1,
                description: 'Energy!!',
                genre: 'Bass',
                duration: 400.200,
                songPhoto: 'photoURL',
            },
            2:{
                id: 2,
                title: 'Island',
                user_id: 1,
                description: 'Euphoric Vibes!',
                genre: 'Dubstep',
                duration: 350.450,
                songPhoto: 'photoURL',
            }
        },
        
        songLikes: {
            1: {
                id: 1,
                userId: 4,
                songId: 2
            },
            2: {
                id: 2,
                userId: 3,
                songId: 1
            }
        },

        songComments: {
            3: {
                id: 3,
                authorId: 2,
                songId: 1,
                body: "Wow, cool track!"
            }
            4: {
                id: 4,
                authorId: 5,
                songId: 1,
                parentId: 3,
                body: "Agreed! Very cool!"
            }
        }
    },

    session: {
        currentUser: 1,
        currentPlayingSong: 2
    },

    ui: {
        modal: true/false
    },

    errors: {
        sessionErrors: ["Incorrect username/password combination."],
        songErrors: ["Song Title cannot be blank."],
        userError: ["Username already taken"]
    }
}
```