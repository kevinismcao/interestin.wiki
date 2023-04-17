```js
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "demo_user",
           pinsId: [1],
           boardsId: [1],
           followers: [2, 3],
           following: [2],
           boardsFollowing: [2, 3]
       },
       2: {
           id: 2,
           username: "kevin123",        
           pinsId: [2,3], 
           boardsId: [2,3],
           followers: [1, 3],
           following: [1],
           boardsFollowing: [2, 3]
       },
       3: {
           id: 3,
           username: "jj329",          
           pinsId: [], 
           boardsId: [],
           followers: [],
           following: [1, 2],
           boardsFollowing: [1]
       }
    },
     pins: {
       1: {
           id: 1,
           title: "Snowboarding",
           description: "", 
           uploaderId: 1,
           boardId: 1,
           url: ""
       },
       2: {
           id: 2,
           title: "Wallpaper",
           description: "cool photo", 
           uploaderId: 2,
           boardId: [2] 
           url: ""
       },
       3: {
           id: 3,
           title: "Great Wall",
           description: "top 10 spots in Beijing", 
           uploaderId: 2,
           boardId: [3] 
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
           pinsId: [1]
        },
        2: {
           id: 2,
           name: "Wall paper collection",
           description: "image collection",
           public: true, 
           ownerId: 2,
           pinsId: [2]
        },
        3: {
           id: 3,
           name: "Travel",
           description: "Place I want to visit",
           public: true, 
           ownerId: 2,
           pinsId: [3]
        }
     },
     follows: {
        1: {
           id: 1,
           follower_id: 1,
           followee_id: 2
        },
        2: {
           id: 2
           follower_id: 2,
           followee_id: 1
        },
        3: {
           id: 3
           follower_id: 3,
           followee_id: 1
        },
        4: {
           id: 4
           follower_id: 3,
           followee_id: 2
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