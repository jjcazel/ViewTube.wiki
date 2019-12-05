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

 videos: { 
   29: {
       id: 29,
       title: "Dah, dah ,dah!!",
       description: " Dramatic Chipmunk (viral)",
       creatorId: 58,
       created_at: "Nov  6, 2019",
       videoUrl: "/rails/active_storage/blobs/dramatic_chipmunk360p.mp4",
       views: 3
},
   67: { 
      id: 67,
      title: "Hessy is back in town!",
      description: "You will never believe what happened!",
      creatorId: 28,
      created_at: "Nov 8, 2019",
      _likes: 78,_(to be added)
      _dislikes: 3,_(to be added)
      videoURL: "?",
      _commentsId: [56, 78, 91, 25, 68],_(to be added)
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