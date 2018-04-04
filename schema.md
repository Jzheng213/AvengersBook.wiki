## Users
| column name | data type | details |
|---|---|---|
|id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
|email|string|not null, unique, indexed|
|phone_number| integer |not null, unique, indexed|
| birthday | date | |
| gender | string | |
| profile_pic_url | string | |
| cover_photo_url | string | |
| password_digest | string | not null |
| session_token | string | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

## Posts
| column name | data type | details |
|---|---|---|
|id | integer | not null, primary key |
|body | string | not null |
|author_id | integer | not null, indexed, foreign key User |
| content_url | string | |
| created_at | datetime | not null|
| updated_at | datetime | not null |

## Comments
| column name | data type | details |
|---|---|---|
|id | integer | not null, primary key |
|body | string | not null |
| author_id | integer | not null, indexed, foreign key User |
| post_id | integer | not null, indexed, foreign key Post |
| parent_comment_id | integer | indexed, foreign key Comment |
| created_at | datetime | not null|
| updated_at | datetime | not null |

## Likes
| column name | data type | details |
|---|---|---|
|id | integer | not null, primary key |
|liker_id | integer | not null, indexed, foreign key User |
| post_id | integer | indexed, foreign key Post |
|comment_id | integer | indexed, foreign key Comment |
| created_at | datetime | not null|
| updated_at | datetime | not null |

## Friends
| column name | data type | details |
|---|---|---|
|id | integer | not null, primary key |
|requestor_id | integer | not null, indexed, foreign key User |
|receiver_id | integer | not null, indexed, foreign key User |
| status | string | not null, included in ['pending','accepted','rejected'] |
| created_at | datetime | not null|
| updated_at | datetime | not null |

