```{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "hot milk",
        album_id: 1,
        ord:1,
        comments: [1,2,3]
        likedBy: [2,3]
      },
      2: {
        id: 2,
        body: "~ramune~",
        album_id: 2,
        ord: 2,
        comments: [12,145],
        likedBy; [4,5]
      }
    },
    albums: {
      1: {
        id: 1,
        title: "ordinary songs 1",
        user_id: 1,
        img_url: sampleimage.org/ordinarysongs1,
        tracksInAlbum: [1,2,3,4,5]
      },
      2: {
        id: 2,
        body: "ordinary songs 2",
        album_id: 2,
        user_id: 2,
        img_url: sampleimage.org/ordinarysongs2,
        tracksInAlbum: [6,7,8,9,10]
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
        img_url: "sampleimage.org/ujico"
        liked_tracks: [3,4]
        liked_albums: [1,2]
        created_album: [1,2]
      }
      2: {
        id: 2,
        username: "timBak",
        img_url: "sampleimage.org/timbak"
        liked_tracks:[1,2]
        liked_albums[1,2]
      },
      3: {
        id: 3,
        username: "megumin",
        img_url: "sampleimage.org/explosion"
        liked_tracks:[2,3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    id: 14,
    username: "hadouken",
    img_url: "sampleimage.org/hadouuuuuuken"
  }
}