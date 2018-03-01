## Users
| column name | data type | details |
|---|---|---|
|id | integer | not null, pk |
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