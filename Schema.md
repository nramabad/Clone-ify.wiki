## albums

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
|  title | string  | not null  |
| artist_id  | integer  | not null  |
|  created_at |  datetime | not null  |
| updated_at | datetime | not null |
| index_on_artist_id | index | |

## artists

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| index | index | not null, primary key |
| name | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## follows
`joins table`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | |
| follow_id | integer | |
| follow_type | string | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references the users table
* followable_id will reference either the playlists or artists tables
* indexing on [:user_id, :followable_id], unique: true


## playlist songs 
_joins table_

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| song_id" | integer | not null |
| playlist_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* indexing on `playlist_id, unique: true`
* indexing on `[:song_id, :playlist_id], unique: true`
* `song_id` references the `songs` table
* `playlist_id` references the `playlists` table

## `playlists`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null |
| description| text | |
| user_id | integer | not null, foreign key |
|  created_at |  datetime | not null  |
| updated_at | datetime | not null |

* indexing on `user_id`
* `user_id` references the `users` table

## `songs`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null |
| album_id | integer | not null, foreign key |
|  created_at |  datetime | not null  |
| updated_at | datetime | not null |

* indexing on `artist_id`
* indexing on `album_id`
* `album_id` references the `albums` table

## `user_follows`
_joins table_

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| follower_id | integer | not null, foreign key | 
| followee_id | integer | not null, foreign key |
|  created_at |  datetime | not null  |
| updated_at | datetime | not null |

* indexing on `followee_id`
* indexing on `[:follower_id, :followee_id], unique: true`
* `follower_id` & `follower_id` reference the `users` table

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| session_token | string | not null |
| password_digest | string | not null |
|  created_at |  datetime | not null  |
| updated_at | datetime | not null |

* indexing on `username, unique: true`
* indexing on `email, unique: true`
* indexing on `session_token`