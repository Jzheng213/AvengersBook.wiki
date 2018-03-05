```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "Something cool",
        content_url: "this_could_be_a_vide_or_image.file",
        author_id: 3,
        likes: 5,
        liker_ids: [4, 53, 23, 24, 59],
        comment_ids: [42, 9, 4, 15],
        current_user_likes: false
      }
    },
    comments: {
      1: {
        id: 1,
        body: "is it cool?",
        img_url: "",
        author_id: 14,
        post_id: 2,
        likes: 0,
        liker_ids: [],
        comment_ids: [],
        current_user_likes: false
      }
    },
    users: {
      13: {
        id: 13,
        full_name: "Jack Zheng",
        img_url: "smiling_jack.png",
        birthday: "02/13/1988",
        post_ids: [15, 23, 94, 23, 3, 14]
      }
    },
    friend_requests: {
      503: {
        id: 503,
        requestor_id: 35
      }
    },
    notifications: {
      1: { 
        id: 1,
        post_id: 3,
        related_user_id: 15,
        type: 'unlike'
      }
    }
  },
  ui: {
    loading: true/false,
    modals: [],
    dropdowns: []
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: {
    id: 13,
    full_name: "Jack Zheng",
    img_url: "smiling_jack.png",
    friend_ids: [3, 14, 15, 69, 54, 96, 25, 25],
    friend_request_ids: [503]
  }
}
```