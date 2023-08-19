_Noiseframe uses the following routes to connect to the server:_

## Authentication
* Users can sign up.
  * `POST /api/auth/signup`
* Users can log in.
  * `POST /api/auth/login`
* Users can log out.
  * `POST /api/auth/logout`

## Songs
* Users can view all songs they have created.
  * `GET /api/currUser/songs`
* Users can view/edit a song by id.
  * `GET /api/songs/:id`
* Users can create a new song.
  * `POST /api/songs/`
* Users can save changes to a song.
  * `PUT /api/songs/:id`
* Users can delete a song.
  * `DELETE /api/songs/:id`

## Tracks
* Users can view all tracks for a song they have created.
  * `GET /api/songs/:id/tracks`
* Users can view/edit a track by id.
  * `GET /api/tracks/:id`
* Users can create a new track.
  * `POST /api/songs/:id/tracks/`
* Users can save changes to a track.
  * `PUT /api/tracks/:id`
* Users can delete a track.
  * `DELETE /api/tracks/:id`

## Instruments
* Users can view all instruments they have created.
  * `GET /api/currUser/instruments`
* Users can view/edit an instrument by id.
  * `GET /api/instruments/:id`
* Users can create a new instrument.
  * `POST /api/instruments`
* Users can save changes to an instrument.
  * `PUT /api/instruments/:id`
* Users can delete an instrument.
  * `DELETE /api/instruments/:id