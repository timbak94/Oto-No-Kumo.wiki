```{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "hot milk",
        album_id: 1,
        ord:1,
        commentIds: [1,2,3]
        likedUserIds: [2,3]
      },
      2: {
        id: 2,
        body: "~ramune~",
        album_id: 2,
        ord: 2,
        commentIds: [12,145],
        likedUserIds; [4,5]
      }
    },
    albums: {
      1: {
        id: 1,
        title: "ordinary songs 1",
        user_id: 1,
        img_url: sampleimage.org/ordinarysongs1,
        trackIds: [1,2,3,4,5]
      },
      2: {
        id: 2,
        body: "ordinary songs 2",
        album_id: 2,
        user_id: 2,
        img_url: sampleimage.org/ordinarysongs2,
        tracksIds: [6,7,8,9,10]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "sik beetz dood",
        track_id: 1,
        user_id: 1,
      },
      2: {
        id: 2,
        body: "cowabunga",
        track_id: 2,
        user_id: 4,
      }
    },
    users: {
      1: {
        id: 1,
        username: "ujico",
        img_url: "sampleimage.org/ujico",
        likedTrackIds: [3,4],
        likedAlbumIds: [1,2],
        createdAlbumIds: [1,2]
      }
      2: {
        id: 2,
        username: "timBak",
        img_url: "sampleimage.org/timbak",
        likedTrackIds:[1,2],
        likedAlbumIds: [1,2],
        createdAlbumIds: [3,4]
      },
      3: {
        id: 3,
        username: "megumin",
        img_url: "sampleimage.org/explosion",
        likedTrackIds:[2,3],
        createdAlbumIds: []
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: { login: [], signup: [], },
    userErrors: {}, 
    albumErrors: { create: [], edit: [], delete: [] },
    trackErrors: { create: [], edit: [], delete: [] },
    commentErrors: { create: [], delete: [] },
  },
  session: {
    id: 14
  }
}