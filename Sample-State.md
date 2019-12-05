```
{
 entities: {
  users: {
   1: { 
       id: 1,
       firstName: "Jarrod",
       lastName: "Hazel",
       email: "Jayrod@gmail.com",
       _uploadedVideos: [16, 2],_(to be added)
       _likedVideos: [3, 8, 22],_(to be added)
   },
   29: { 
       id: 29,
       firstName: "Casey",
       lastName: "Dobrick",
       email: "casey@gmail.com",
  },
},

 video: { 
   29: {
      id: 29,
      title: "Dah, dah ,dah!!",
      likes: 129,
      dislikes: 13,
      description: " Dramatic Chipmunk (viral)",
      creatorId: 58,
      created_at: "Nov  6, 2019",
      videoUrl: "/rails/active_storage/blobs/dramatic_chipmunk360p.mp4",
      commentsCount: 3,
      commentsId: [3, 8, 19],
      views: 3
},
   67: { 
      id: 67,
      title: "Hessy is back in town!",
      likes: 78,
      dislikes: 3,
      description: "You will never believe what happened!",
      creatorId: 28,
      created_at: "Nov 8, 2019",
      videoURL: "?",
      commentsCount: 5,
      commentsId: [56, 78, 91, 25, 68],
      views: 6
   },
 },

  comments: {
     44: {
      id: 44,
      body: "Who came here after seeing this on reddit?",
      userId: 32, 
      videoId: 88,
      first_name: "casey",
      last_name: "jones"
  },
     48: {
      id: 48,
      body: "This is the craziest pumpkin contest ever!",
      userId: 8, 
      videoId: 675,
      first_name: "Will",
      last_name: "Smish"
   },
 },

 views: {
     1: {
      id: 1,
      video_id: 29,
      user_id: 58
   },
 },

 errors: {
    session: [Incorrect Username or Password]
  },
}



```