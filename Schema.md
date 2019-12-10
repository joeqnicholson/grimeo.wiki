# Database Schema
## `users`
column type|data type| details
---:|:-----------|:-----|
id|integer|not null, primary key
username|	string|	not null, indexed, unique
email|	string|	not null, indexed, unique
password_digest|string|	not null
session_token|	string|	not null, indexed, unique
created_at|	datetime|	not null
updated_at|	datetime|	not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `videos`
column type|data type| details
---:|:-----------|:-----|
id|integer|not null, primary key
user_id|	integer|	not null, indexed, foreign key
title|string|not null
description| string| null okay
plays(bonus)|integer|not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

* user_id references users, indexed
* index on user_id


## `comments`
column type|data type| details
---:|:-----------|:-----|
id|integer|not null, primary key
user_id|	integer|	not null, indexed, foreign key
video_id| integer| not null, indexed, foreign key
body|string|not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

* user_id references users
* video_id references videos


## `likes`
column type|data type| details
---:|:-----------|:-----|
id|integer|not null, primary key
user_id|	integer|	not null, indexed, foreign key
video_id| integer| not null, foreign key
created_at|	datetime|not null
updated_at|	datetime|not null

* user_id references users
* video_id references videos
* index on user_id
* unique index relationship between video and user id's