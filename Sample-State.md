```
{
 entities: {
  users: {
   1: { 
       id: 1,
       username: "BigJ",
       firstName: "Jarrod",
       lastName: "Hazel",
       imageUrl: "http://imagehostingsite.com",
       uploadedVideos: [16, 2],
       likedVideos: [3, 8, 22],
   },
   29: { 
       id: 29,
       username: "TheCreator",
       firstName: "Casey",
       lastName: "Dobrick",
       imageUrl: "http://imagehostingsite.com",
       uploadedVideos: [3, 12, 45, 56, 67],
       likedVideos: [16, 34, 42],
  },
},

 videos: { 
   25: { 
      id: 25,
      creatorId: 62,
      title: "She kissed my girlfriend!",
      description: "Things got heated...",
      likes: 432786,
      dislikes: 1,
      videoURL: "?",
      commentsId: [33, 55, 9],
      created?: "2 Days"
   },
   67: { 
      id: 67,
      creatorId: 28,
      title: "Hessy is back in town!",
      description: "You will never believe what happened!",
      likes: 1289078,
      dislikes: 423,
      videoURL: "?",
      commentsId: [56, 78, 91, 25, 68],
      created?: "5 Days"
   },
 },

 comments: {
     44: {
      id: 44,
      userId: 32, 
      videoId: 88,
      parentCommentId: 21,
      body: "Who came here after seeing this on reddit?",
      childComments: [],
    },
    48: {
      id: 48,
      userId: 8, 
      videoId: 675,
      parentCommentId: 89,
      body: "This is the craziest pumpkin contest ever!",
      childComments: [],
   },
 },
}

UI: {

  ???
 },

errors: {
 session: [Incorrect Username or Password]
  }
}



```