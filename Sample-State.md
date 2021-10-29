```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "erinmichelleeee@gmail.com",
        username: “erinmichelleeee”,
      },
      2: {
        id: 2,
        email: "lilly_951@gmail.com",
        username: “lilly951”,
      }
      3: {
        id: 3,
        email: "stevesss@gmail.com",
        username: “stevesss”,
      }
    },
    boards: {
      1: {
        id: 1,
        userId: 1,
        title: “home office”,
        description: “small footprint home office layouts”,
      },
      2: {
        id: 2,
        userId: 2,
        title: “halloween costume ideas”,
        description: “spooky”,
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 2,
        title: “fall inpso”,
        description: “10 cute ways to wear flannel”,
        boardId: 2,
        destination_link: "blog.url.com"
      },
      2: {
        id: 2,
        userId: 1,
        title: “latte art”,
        description: “swan latte art”,
        boardId: 1,
        destination_link: "blog.url.com"
      }
    },
    boardPins: {
      1: {
        id: 1,
        boardId: 1,
        pinId: 2,
      },
      2: {
        id: 2,
        boardId: 2,
        pinId: 2,      }
    },
    follows: {
      1: {
        id: 1,
        follower_id: 1,
        followee_id: 2,
      }
    },
    ui: {
        loading: true / false,
        modal: true / false
    },
    errors: {
        login: [“Incorrect username / password combination"],
        postForm: ["Image url cannot be blank"],

    },
    session: { currentUser: 2 }
  }
}
```