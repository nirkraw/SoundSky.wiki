Our components are organized as follows:

* Root
  * App 
    * NavBar
    * (Main component goes here)
    * Footer
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Welcome Page
* /login
  * SessionForm
* /signup
  * SessionForm
* /discover
  * MixedSelection
  * PlaylistIndex(random)
* /:playlistId
  * PlaylistShow
  * ListenHero 
  * TrackIndex
* /:trackId
  * ListenHero
  * TrackShow
  * CommentsIndex
* /upload
  * Upload track(s) form
* /userId
  * UserShow
  * TrackIndex(full)
  * PlaylistIndex(hosted)
* /library
  * PlaylistIndex(liked)
* /stream
  * TrackIndex(full, random) 