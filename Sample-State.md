```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "june6",
                email: "june@email.com",
                firstName: "June",
                lastName: "Seong",
                birthdate: "June 25, 1993",
                gender: "Female",
                introMessage: "Hello World!",
                profImgUrl: "google.com/prof1.jpg",
                coverImgUrl: "google.com/cover1.jpg",
                createdAt: "March 30, 2020",
                authoredPostIds: [1, 2],
                friendsIds: [2]
            },
            2: {
                id: 2,
                username: "koba123",
                email: "koba@email.com",
                firstName: "Koba",
                lastName: "Bark",
                birthdate: "March 1, 2010",
                gender: "Male",
                introMessage: "Woof!",
                profImgUrl: "google.com/prof2.jpg",
                coverImgUrl: "google.com/cover2.jpg",
                createdAt: "March 30, 2020",
                authoredPostIds: [3],
                friendIds: [1]
            }
        },
        posts: {
            1: {
                id: 1,
                userId: 1,
                body: "I am hungry",
                imgUrl: "google.com/random.png",
                commentIds: [2],
                likeIds: [3, 5, 9],
                createdAt: "March 30, 2020",
            },
            2: {
                id: 2,
                userId: 1,
                body: "Please like my photo",
                imgUrl: "google.com/selfie.jpg",
                commentIds: [1],
                likeIds: [1, 2, 10, 12, 13, 20, 21, 30, 99],
                createdAt: "March 30, 2020",
            },
            3: {
                id: 3,
                userId: 2,
                body: "Image is optional",
                commentIds: [],
                likeIds: [4, 6],
                createdAt: "March 30, 2020",
            }
        },
        comments: {
            1: {
                id: 1,
                userId: 2,
                postId: 2,
                body: "I love your picture!",
                createdAt: "March 30, 2020",
                likeIds: [88]
            },
            2: {
                id: 2,
                userId: 1,
                postId: 3,
                body: "What do you want for lunch?",
                createdAt: "March 30, 2020",
                likeIds: []
            }
        }
    },
    ui: {
        loading: true/false,
    },
    session: {
      currentUserId: 2
    },
    errors: {
      login: ["Incorrect username/password combination"],
      postForm: ["Post body cannot be blank"]
    }
}
```