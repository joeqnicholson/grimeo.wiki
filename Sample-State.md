 {
    entitites: {
        users: {
            12: {
                id: 12,
                username: "jimbo",
                email: "jimbo@danny.com",
            }
        },
        videos: {
            8: {
                title: "jackolanterns",
                description: " look at them all!",
                videoFileUrl: "http.//exampleHostedVideoURL.com/jacko"
                creatorId: 16
                plays: 10490
            },
               6: {
                title: "goblins and ghosts!",
                description: " don't watch alone! Muahahaha",
                videoFileUrl: "http.//exampleHostedVideoURL.com/goblins"
                creatorId: 20
                plays: 905994
            }

        },
        comments: {
            19: {
                userId: 4,
                videoId: 6,
                body: "OOOH, SPOOKY!"
            }
            20: {
                userId: 9,
                videoId: 6,
                body: "my legs are shaking!"
            }
        },
        likes: {
            4: {
                likerId: 10,
                videoId: 6,
            }
            7: {
                likerId: 20,
                videoId: 6,
            }
        },
    }
        ui: {
            loading: true/false
          },
        errors: {
        login: ["Incorrect email/password combination"],
        videoForm: ["Video title cannot be blank"],
        },
        session: { currentUserId: 12 }
 }


