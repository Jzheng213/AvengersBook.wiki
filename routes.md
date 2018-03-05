## Frontend Routes

* / - login
* / - sign up
* /newsfeed - news feed
* /users/:userId - user profile
* /users/:userId/ - user's friends

## Backend Routes

### session
* POST /api/session - login user
* DELETE /api/session - logout user

### users
* GET /api/users - retrieve users
* GET /api/users/:userId - retrieve detailed user information
* POST /api/users - create new account
* PATCH /api/users/:userId - edit account information
* DELETE /api/users - delete account

### feed
* GET /api/feed - grabs all posts and comments of user and user's friends

### posts
* GET /api/posts - return posts and comments
* POST /api/posts - create post
* PATCH /api/posts/:postId - edit post
* DELETE /api/posts/:postId - delete post

### comments
* POST /api/comments - create comment
* PATCH /api/comments/:commentId - edit comment
* DELETE /api/comments/:commentId - delete comment

### likes
* POST /api/posts/:postId/like - like post
* DELETE /api/posts/:postId/unlike - unlike post
* POST /api/comments/:commentId/like - like comment
* DELETE /api/comments/:commentId/unlike - unlike comment

### friends
* GET /api/friends - get all friends to display to current user
* POST /api/users/:userId/add_friend - add friend
* DELETE /api/users/:userId/remove_friend - remove friend

### friend_requests
* GET /api/friend_requests - get all friend requests to display to current user
* POST /api/users/:userId/request_friend - make new friend request
* PATCH /api/users/:userId/accept_request - accept friend request
* DELETE /api/users/:userId/reject_request - reject friend request

### notifications
* GET /api/notifications - return notifications to current user
* POST /api/notifications - create new notification
* PATCH /api/notifications/:notificationId - change notification from read to unread



