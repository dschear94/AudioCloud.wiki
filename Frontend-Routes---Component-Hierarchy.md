Our components are organized as follows:

* Root

      * App

          1. NavBar

          2. (main component goes here)

          3. MusicBar


The following routes, defined in App, will render components between NavBar and MusicBar.

* /

   1. Splash

* /login

   1. SessionForm

* /signup

   1. SessionForm

* /discover

   1. TrackIndex

   2. TrackIndexItem

* /upload
   1. UploadTrackForm

* /:artistId

   1. ProfileComponent

   2. TrackIndex

   3. TrackIndexItem

* /:artistId/:trackId

   1. TrackShow

   2. CommentIndex

   3. CommentForm

* /:artistId/likes

   1. TrackIndex

   2. TrackIndexItem
