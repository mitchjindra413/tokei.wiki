```
Users Document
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
  followers: [
    {
    type: Schema.Types.ObjectId,
    ref: "users"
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
 })
}
```