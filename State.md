```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "user1",
                email: "user1@something.com"
                authoredProjectIds: [2],
                authoredCommentIds: [1, 6, 7]
            },
            2: {
                id: 2,
                username: "user2",
                email: "user2@something.com",
                authoredProjectIds: [1],
                authoredCommentIds: [2, 3, 4, 9]
            }
        },
        projects: {
            1: {
                id: 1,
                title: "Freeze Dried Shrimp Treats",
                body: "Here's how to make shrimp treats for your cat!",
                stepIds: [1, 2, 3, 4],
                authorId: 2,
                commentIds: [1, 4, 7],
                    steps: {
                    1: {
                        id: 1,
                        body: "1. Preheat the oven to 450",
                        postId: [1]
                    },
                    2: {
                        id: 2,
                        body: "2. Measure out 2 cups of flour"
                        postId: [1]
                    }
                },
            },
            2: {
                id: 2,
                title: "Giant Cat Tree",
                body: "Your cat will love to climb on this!",
                stepIds: [5, 6, 7, 8],
                authorId: 1,
                commentIds: [2, 6],
                    steps: {
                    1: {
                        id: 1,
                        body: "1. Trace a 12 inch circle on the wood square,
                        postId: [1]
                    },
                    2: {
                        id: 2,
                        body: "2. Cut the circle and sand the edges"
                        postId: [1]
                    }           
                }
            },
        comments: {
            1: {
                id: 1,
                body: "My cat HATED these. Wouldn't touch it!",
                postId: 1,
                authorId: 2
            },
            2: {
                id: 1,
                body: "Fantastic project! So much fun to build.",
                postId: 2,
                authorId: 3
            },
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Invalid credentials!"],
        projectForm: ["Project cannot be blank"],
        commentForm: ["Comment cannot be blank"]
    },
    session: { 
        currentUserId: 2 
    }
}
```