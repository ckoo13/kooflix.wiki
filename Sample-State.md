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
                user_id: 1,
                avatar: "assets/images/avatars/profilepic1"
            },
            2: {
                id: 2,
                name: "Cailyn",
                user_id: 1,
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
                video_type: "TV"
            },
            2: {
                id: 2,
                title: "The Dark Knight",
                description: "With the help of allies Lt. Jim Gordon (Gary Oldman) and DA Harvey Dent (Aaron Eckhart), Batman (Christian Bale) has been able to keep a tight lid on crime in Gotham City. But when a vile young criminal calling himself the Joker (Heath Ledger) suddenly throws the town into chaos, the caped Crusader begins to tread a fine line between heroism and vigilantism.",
                rating: "PG-13",
                year: 2008,
                runtime: "2h 32min",
                video_type: "movie"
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
                video_id: 1,
                profile_id: 1
            },
            2: {
                id: 2,
                video_id: 2,
                profile_id: 1
            }
        },
        video_genres: {
            1: {
                id: 1,
                video_id: 1,
                genre_id: 2
            },
            2: {
                id: 2,
                video_id: 2,
                genre_id: 1
            }
        }
    },
    ui: {
        loading: true/false
    },
    session: {
        currentUserId: 1
    },
    errors: {
        login: ["Incorrect email/password combination"]
    }
}
```