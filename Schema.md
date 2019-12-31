# users
| column name   | datatype      |details|
| ------------- |:-------------:| ----- |
|id|integer|not null, primary key|
| email      | string        | not null, indexed, unique |
| password digest      | string |   not null |
| session token | string      |    not null, indexed, unique |
| created at | datetime | not null |
| updated at | datetime | not null |
* index on `email, unique: true`
* index on `session token, unique: true`
# videos
|column name| datatype| details|
| --- |:---:|---|
|id|integer|not null, primary key|
|user id|integer|not null, indexed, foreign key|
|title|string|not null|
|description|string|not null|
|thumbnail|string|not null|
|published at| datetime | |
|created at| datetime | not null |
|updated at| datetime | not null |
* `user id` references `users`
* index on `user id`
# comments
|column name| datatype| details|
|---|:---:|---|
|id|integer|not null, primary key|
|author id|integer|not null, indexed, foreign key|
|video id|integer|not null, indexed, foreign key|
|body|string|not null|
|created at| datetime | not null |
|updated at| datetime | not null |
* `author id` references `users`
* `video id` references `videos`
* index on `author id`
* index on `video id`
# likes
|column name| datatype| details|
|---|:---:|---|
|id|integer|not null, primary key|
|user id|integer|not null, indexed, foreign key|
|video id|integer|not null, indexed, foreign key|
|created at| datetime | not null |
|updated at| datetime | not null |
* `user id` references `users`
* `video id` references `videos`
* index on `user id`
* index on `video id`
# dislikes
|column name| datatype| details|
|---|:---:|---|
|id|integer|not null, primary key|
|user id|integer|not null, indexed, foreign key|
|video id|integer|not null, indexed, foreign key|
|created at| datetime | not null |
|updated at| datetime | not null |
* `user id` references `users`
* `video id` references `videos`
* index on `user id`
* index on `video id`