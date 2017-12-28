# Functional Component Hierarchy 
* Root (1/4)
   * App 
      * NavBar 
      * MainPage 
      * FooterMusicPlayer

# Nav Bar (1/3)
* NavBar 
   * SessionButtonsContainer
   * SessionButtons

# Session Form (1/2)
* SessionFormContainer
   * SessionFrom

# Profile (1/5)
* AlbumsIndexContainer
   * AlbumIndex
      * AlbumIndexItem
* TracksIndexContainer
   * TrackIndex
      * TrackIndexItem
* PlaylistsIndexContainer
   * PlaylistIndex
      * TrackIndexItem
* LikedTracksIndexContainer (1/11)
   * LikedTracksIndex
      * TrackIndexItem

# Track Show (1/7)
* TrackShowContainer
   * TrackShow
   * CommentFormContainer
      * CommentForm
   * CommentIndexContainer
      * CommentIndex
         * CommentIndexItem
# Album Show (1/8)
* AlbumShowContainer
   * TrackShowContainer
   * TrackIndexContainer 
      * TrackIndexItem

# Footer Music Player (1/10)
* FooterMusicPlayerContainer
   * TrackProgress
      * TrackProgressButton
   * AlbumButton 
   * TrackButton
   * PlaylistIndexButton 
      * PlaylistIndexItem
