## users
* GET /api/users/:userId - display's users tracks
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## tracks
* GET /api/tracks - returns relevant tracks
* GET /api/tracks/:id - returns track 
* POST /api/tracks - upload a track
* PATCH /api/tracks/:id - edit a track
* DELETE /api/tracks/:id - delete a track
## playlists
* GET /api/playlists - returns relevant playlists
* POST /api/playlists - upload a playlist
* PATCH /api/playlists/:id - edit a playlist
* DELETE /api/playlists/:id - delete a playlist
## likes
* POST /api/likes - likes a track or playlist
* DELETE /api/likes/:id - removes like from track or playlist
## comments
* GET /api/tracks/:track_id/comments - returns comments for a track
* POST /api/tracks/:track_id/comments - add comment
* DELETE /api/tracks/:track_id/comments/:comment_id - remove comment