```js
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "demo_user",
           email: "demouser@gmail.com"
       },
       2: {
           id: 2,
           username: "kevin123",  
           email: "kevin@gmail.com"
       },
       3: {
           id: 3,
           username: "jj329",          
           email: "jj@gmail.com"
       }
    },
     pins: {
       1: {
           id: 1,
           title: "Snowboarding",
           description: "", 
           uploaderId: 1,
           url: ""
       },
       2: {
           id: 2,
           title: "Wallpaper",
           description: "cool photo", 
           uploaderId: 2,
           url: ""
       },
       3: {
           id: 3,
           title: "Great Wall",
           description: "top 10 spots in Beijing", 
           uploaderId: 2,
           url: ""
       }
     },
     comments: {
        1: {
           id: 1,
           description: "This is so cool!", 
           commenterId: 3,
           pinId: 1,
       },
        2: {
           id: 2,
           description: "I want to go there too!", 
           commenterId: 2,
           pinId: 3,
     },
     boards: {
        1: {
           id: 1,
           name: "Sports",
           description: "Crazy shots",
           public: true, 
           ownerId: 1,
        },
        2: {
           id: 2,
           name: "Wall paper collection",
           description: "image collection",
           public: true, 
           ownerId: 2,
        },
        3: {
           id: 3,
           name: "Travel",
           description: "Place I want to visit",
           public: true, 
           ownerId: 2,
        }
     },
     pin_boards: {
        1: {
           id: 1,
           pin_id: 1,
           board_id: 2
        },
        2: {
           id: 2
           pin_id: 2,
           board_id: 2
        },
        3: {
           id: 3
           pin_id: 3,
           board_id: 1
        },
        4: {
           id: 4
           pin_id: 3,
           board_id: 2
        }
     },
     follows: {
        1: {
           id: 1,
           follower_id: 1,
           board_id: 2
        },
        2: {
           id: 2
           follower_id: 2,
           board_id: 1
        },
        3: {
           id: 3
           follower_id: 3,
           board_id: 1
        },
        4: {
           id: 4
           follower_id: 3,
           board_id: 2
        }
     },
     likes: {
        1: {
           id: 1,
           liker_id: 1,
           comment_id: 2
        },
        2: {
           id: 2
           liker_id: 2,
           comment_id: 1
        },
   },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    userErrors: ["Username or Password can't be blank"],
    sessionErrors: ["Invalid Username or Password Combination"],
    pinErrors: ["Title can't be blank"],
    boardErrors: ["Name can't be blank"]
  },
  session: { currentUserId: 1 }
  
}

```