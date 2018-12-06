## albums

| column name | data type | details |
|---|---|---|
|  title | string  | null: false  |
| artist_id  | integer  | null: false  |
|  created_at |  datetime | null:false  |
| updated_at | datetime | null:false |
| index_on_artist_id | index | |

## artists

| column name | data type | details |
|---|---|---|
| name | string | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index | index | |


## follows

| column name | data type | details |
|---|---|---|
| user_id | integer | |
| follow_id | integer | |
| follow_type | string | |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index_on_user_id_and_follow_id | index | 

## playlist songs 

| column name | data type | details |
|---|---|---|
| song_id" | integer | null: false |
| playlist_id | integer | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index_on_playlist_id | index | |
| index_on_song_id_and_playlist_id | index | unique: true |

## playlists

| column name | data type | details |
|---|---|---|
| name | string | |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| user_id | integer | |
| index_on_user_id | integer | |

## songs

| column name | data type | details |
|---|---|---|
| name | string | null: false |
| album_id | integer | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index_on_album_id | index |  |

## user follows

| column name | data type | details |
|---|---|---|
| follower_id | integer | null: false | 
| followee_id | integer | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index_on_followee_id | index |  |
| index_on_follower_id_and_followee_id | index | unique: true |

## users

| column name | data type | details |
|---|---|---|
| username | string | null: false |
| email | string | null: false |
| session_token | string | null: false |
| password_digest | string | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
| index | index | unique: true |