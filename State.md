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
                authorId: 2,
                commentIds: [1, 4, 7],
                keywordId: [2, 3]
            },
            2: {
                id: 2,
                title: "Giant Cat Tree",
                body: "Text here with instructions!",
                authorId: 1,
                commentIds: [2, 6],
                keywordIds: [1, 2]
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
        keywords: {
            1: {
                id: 1,
                word: "furniture",
                postIds: [1, 2]
            },
            2: {
                id: 2,
                word: "treats"
                postIds: [2]
            },
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Invalid credentials!"],
        projectForm: ["Project cannot be blank"]
    },
    session: { 
        currentUserId: 2 
    }
}
```