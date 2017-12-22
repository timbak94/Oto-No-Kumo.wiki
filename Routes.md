# Oto No Kumo Routes 

### Frontend Routes 
* /login
* /signup
* /landing - homepage 
* /users/:userId - show a user profile page w/ the user's favorites and produced tracks
* /albums/new-album - make a new album 
* /albums/:albumId - show an album page w/ tracks from the album
* /tracks/new-track - make a new track
* /tracks/:trackId - some tracks will not have albums

# API Endpoints 
### users 
* POST /api/users - sign up 
* GET /api/users - user profile page 

### albums 
* GET /api/albums - get album data for landing page/ future search function
* GET /api/albums/albumId - returns an album 
* POST /api/albums - creates an album 
* PATCH /api/albums/:id - edit an album
* DELETE /api/albums/:id - delete an album 

### tracks 
* GET /api/tracks - get track data for landing page/ future search function
* GET /api/tracks/trackId - returns an track 
* POST /api/tracks - creates an album 
* PATCH /api/tracks/:id - edit an track
* DELETE /api/tracks/:id - delete an track 