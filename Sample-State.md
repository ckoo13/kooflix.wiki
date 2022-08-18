# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "kkoo22@cmc.edu",
            }
        },
        profiles: {
            1: {
                id: 1,
                name: "Calvin",
                userId: 1,
                avatar: "assets/images/avatars/profilepic1"
            },
            2: {
                id: 2,
                name: "Cailyn",
                userId: 1,
                avatar: "assets/images/avatars/profilepic2"
            }
        },
        videos: {
            1: {
                id: 1,
                title: "Itaewon Class",
                description: "An ex-con and his friends fight to make their ambitious dreams for their street bar a reality.",
                rating: "TV-MA",
                year: 2020,
                runtime: "16 episodes",
                videoType: "TV"
            },
            2: {
                id: 2,
                title: "The Dark Knight",
                description: "With the help of allies Lt. Jim Gordon (Gary Oldman) and DA Harvey Dent (Aaron Eckhart), Batman (Christian Bale) has been able to keep a tight lid on crime in Gotham City. But when a vile young criminal calling himself the Joker (Heath Ledger) suddenly throws the town into chaos, the caped Crusader begins to tread a fine line between heroism and vigilantism.",
                rating: "PG-13",
                year: 2008,
                runtime: "2h 32min",
                videoType: "movie"
            }
        },
        genres: {
            1: {
                id: 1,
                name: "sci-fi"
            },
            2: {
                id: 2,
                name: "k-drama"
            }
        },
        lists: {
            1: {
                id: 1,
                videoId: 1,
                profileId: 1
            },
            2: {
                id: 2,
                videoId: 2,
                profileId: 1
            }
        },
        videoGenres: {
            1: {
                id: 1,
                videoId: 1,
                genreId: 2
            },
            2: {
                id: 2,
                videoId: 2,
                genreId: 1
            }
        }
    },
    ui: {
        loading: true/false
    },
    session: {
        currentUser: 1,
        currentProfile: 1
    },
    errors: {
        login: ["Incorrect email/password combination"]
    }
}
```