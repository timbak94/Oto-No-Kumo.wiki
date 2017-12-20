# Functional Component Hierarchy 
* Root 
   * App 
      * NavBar 
      * MainPage 
      * FooterMusicPlayer

# Nav Bar 
* NavBar 
   * SessionButtonsContainer
   * SessionButtons

# Session Form 
* SessionFormContainer
   * SessionFrom

# Profile
* AlbumsIndexContainer
   * AlbumIndex
      * AlbumIndexItem
* TracksIndexContainer
   * TrackIndex
      * TrackIndexItem
* PlaylistsIndexContainer
   * PlaylistIndex
      * TrackIndexItem
* LikedTracksIndexContainer
   * LikedTracksIndex
      * TrackIndexItem

# Track Show 
* TrackShowContainer
   * TrackShow
   * CommentFormContainer
      * CommentForm
   * CommentIndexContainer
      * CommentIndex
         * CommentIndexItem
# Album Show 
* AlbumShowContainer
   * TrackShowContainer
   * TrackIndexContainer 
      * TrackIndexItem

# Footer Music Player 
* FooterMusicPlayerContainer
   * TrackProgress
      * TrackProgressButton
   * AlbumButton 
   * TrackButton
   * PlaylistIndexButton 
      * PlaylistIndexItem
