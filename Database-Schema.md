## Users Document
```
{
 username: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true
  },
  password: {
    type: String,
    required: true
  },
  following: [
    {
    type: Schema.Types.ObjectId,
    ref: "Users"
  }
  ],
  posts: [
    {
      type: PostSchema
    }
  ],
  likedPosts: [
    {
      type: PostSchema
    }
  ],
  profilePhoto: {
    type: String
  },
  profileBio: {
    type: String
  }
 }, {
   timestamps: true
 }

```
## Post Document
```
{
  title: {
     type: String,
     required: true
  },
  description: {
      type: String,
      required: true
  },
  author: {
      type: Schema.Types.ObjectId,
      ref: "User"
  },
  likes: [ 
    {
       type: Schema.Types.ObjectId,
       ref: "Like"
    }
  ],
  likes: [
    {
       type: Schema.Types.ObjectId,
       ref: "User"
    }
  ],
  comments: [
    {
        message: {
             type: String,
             required: true
        },
        author: {
             type: Schema.Types.ObjectId,
             ref: "users"
         },
         date: {
             type: Date,
             default: Date.now
         }
     }
  ]
}, {
  timestamps: true
}