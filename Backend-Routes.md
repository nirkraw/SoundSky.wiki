## users
* GET /api/users/:userId - returns user's profile
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## tracks
* GET /api/tracks - returns tracks
* GET /api/tracks/:id - returns a track
* POST /api/tracks - uploads a track
* PATCH /api/tracks/:id - edit a track's information
* DELETE /api/tracks/:id - remove a track
## likes
* POST /api/likes - creates a like for a track
* DELETE /api/likes/:id - remove a like from a track
## comments
* GET /api/tracks/:track_id/comments - returns comments for a track
* POST /api/tracks/:track_id/comments - create a comment on a track
* DELETE /api/tracks/:track_id/comments - remove a comment from a track