# users
|column_name     |data_type      |details                       |
| -------------- |:-------------:| ---------------------------- |
|id              |integer        |not null, primary key         |
|username        |string         |not null, indexed, unique     |
|password_digest |string         |not null                      | 
|session_token   |string         |not null, indexed, unique     |
|created_at      |datetime       |not null                      |
|updated_at      |datetime       |not null                      |
* index on `username, unique: true`
* index on `session_token, unique: true`
# videos
|column_name     |data_type      |details                       |
| -------------- |:-------------:|------------------------------|
|id              |integer        |not null, primary key         |
|user_id         |integer        |not null, indexed, foreign key|
|title           |string         |not null                      |
|description     |string         |not null                      |
|views           |integer        |not null, default: 0          |
|published_at    |datetime       |                              |
|created_at      |datetime       |not null                      |
|updated_at      |datetime       |not null                      |
* `user_id` references `users`
* index on `user_id`
# comments
|column_name     |data_type      |details                       |
|----------------|:-------------:|------------------------------|
|id              |integer        |not null, primary key         |
|user_id         |integer        |not null, indexed, foreign key|
|video_id        |integer        |not null, indexed, foreign key|
|body            |string         |not null                      |
|created_at      |datetime       |not null                      |
|updated_at      |datetime       |not null                      |
* `user_id` references `users`
* `video_id` references `videos`
* index on `author_id`
* index on `video_id`
# likes
|column_name     |data_type      |details                       |
|----------------|:-------------:|------------------------------|
|id              |integer        |not null, primary key         |
|user_id         |integer        |not null, indexed, foreign key|
|likeable_id     |integer        |not null, indexed, foreign key|
|likeable_type   |string         |not null                      |
|liked           |boolean        |not null                      |
|created_at      |datetime       |not null                      |
|updated_at      |datetime       |not null                      |
* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id` uniqueness on scope of `likeable_id` and `likeable_type`
