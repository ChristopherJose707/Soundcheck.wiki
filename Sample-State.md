```javascript
{
    entities: {

        users: {
            1: {
                id: 1,
                description: "EDM DJ"
                username: '7lion',
                displayName: 'Seven Lions'
                profilePicture: 'profileURL',
                profileBanner: 'bannerURL',
                trackIds: [7, 2, 3, 4]
            },
        },

        songs: {
            1: {
                id: 1,
                title: 'After Dark',
                userId: 1,
                description: 'Energy!!',
                genre: 'Bass',
                duration: 400.200,
                songUrl: 'songURL',
                songPhoto: 'photoURL',
                commentIds: [1,2,3]
            },
            2:{
                id: 2,
                title: 'Island',
                userId: 1,
                description: 'Euphoric Vibes!',
                genre: 'Dubstep',
                duration: 350.450,
                songUrl: 'songURL',
                songPhoto: 'photoURL',
            }
        },
        

        songComments: {
            3: {
                id: 3,
                authorId: 2,
                songId: 1,
                parentId: null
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
        
    },

    ui: {
        modal: true/false
        musicPlayer: {
                    playing: true/false,
                    currentSongId: null,
                    randomSongs: [],
                    previousPlayed: []

        }
        
    }

    errors: {
        sessionErrors: ["Incorrect username/password combination."],
        songErrors: ["Song Title cannot be blank."],
        userError: ["Username already taken"]
    }
}
```