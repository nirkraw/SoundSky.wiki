## users

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| username      | string        | not null, indexed, unique |
| email         | string        | not null, indexed, unique |
| session_token | string        | not null, indexed, unique |
| created_at    | data          | not null |
| updated_at    | data          | not null |

* index on _username_, unique: true
* index on _email_, unique: true
* index on _session_token_, unique: true

## tracks

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| artist_id     | integer       | not null, indexed, foreign_key |
| playlist_id   | integer       | not null, unique |
| title         | string        | not null |
| genre         | string        | not null |


* index on _title_
* _artist_id_ references _users_, unique: true
* _playlist_id_ references _playlists_, unique: true

## playlists

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| title         | string        | not null |
| host_id       | integer       | not null, foreign_key |
| track_id      | integer       | not null |
| genre         | string        | not null |


* index on _title_
* _host_id_ references _users_, unique: true
* _host_id_ references _tracks_, unique: true

## likes  

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| user_id       | string        | not null, indexed, foreign_key |
| track_id       | integer      | not null, indexed, foreign_key |

* index on _user_id__, references __users__
* index on _track_id__, references __tracks__

## comments 

| **Column Name**| **Data type**| **Details**|
| ------------- |:-------------:|:-----------------:|
| id            | integer       | not null, primary |
| user_id       | string        | not null, indexed, foreign_key |
| track_id      | integer       | not null, indexed, foreign_key |
| comment_id    | integer       | not null, indexed, foreign_key |

* index on __user_id__, references __users__
* index on __track_id__, references __tracks__
* index on __comment_id__, references __comments__