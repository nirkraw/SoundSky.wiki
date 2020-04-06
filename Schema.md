## users

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| username      | string        | not null, indexed, unique |
| email         | string        | not null, unique |
| session_token | string        | not null, indexed, unique |
| password_digest | string        | not null |
| created_at    | data          | not null |
| updated_at    | data          | not null |

* index on _username_,  unique: true
* index on _email_,  unique: true
* index on _session_token_,  unique: true

## tracks

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| artist_id     | integer       | not null, indexed, foreign_key |
| playlist_id   | integer       |  |
| title         | string        | not null |
| description   | string        |  |
| genre         | string        |  |
| created_at    | data          | not null |
| updated_at    | data          | not null |

* index on _title_
* _artist_id_ references _users_
* _playlist_id_ references _playlists_


## playlists

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| host_id       | integer       | not null, foreign_key |
| playlist_type | string        | not null |
| title         | string        | not null |
| description   | string        |  |
| genre         | string        |  |



* index on _title_
* _host_id_ references _users_
* _playlist_type_ is [Playlist, Album, EP, Single, Collaboration] 

## likes  

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| user_id       | string        | not null, indexed, foreign_key |
| track_id       | integer      | not null, indexed, foreign_key |

* index on _user_id_,  references _users_
* index on _track_id_,  references _tracks_

## comments 

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| user_id       | string        | not null, indexed, foreign_key |
|body           | string        | not null,
| track_id      | integer       | not null, indexed, foreign_key |
| parent_comment_id    | integer       | not null, indexed, foreign_key |

* index on _user_id_,  references _users_
* index on _track_id_,  references _tracks_
* index on _comment_id_,  references _comments_