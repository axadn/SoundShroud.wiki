````js
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "this song is the bomb",
        author_id: 11,
      },
      99: {
        id: 99,
        body: "nice percussion",
        author_id: 23,

    },  
    tracks: {
      12: {
        id: 12,
        title: "Bad Romance Dubstep remix",
        image_url: "https://soundShroud.com/assets/1ffv4vt.jpg",
        artist_id: 11,
        comment_ids: [1,99]
      },
      13: {
        id: 13
        title: "Poker Face",
        image_url: "https://soundShroud.com/assets/15rtf9vt.jpg",
        artist_id: 11
      }
    }
    users: {
      19: {
        id: 11,
        username: "littleMawnster",
        location: "San Francisco",
        image_url : "https://soundShroud.com/assets/fafefefe.jpg",
        banner_url: "https://soundShroud.com/assets/ash67y.jpg",
        track_ids: [12,13]
      }
      23: {
        id: 23,
        username: "Lemon",
        location: "L.A",
        image_url : "https://soundShroud.com/assets/fafefefe.jpg",
        banner_url: "https://soundShroud.com/assets/ash67y.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    upload: ["Track must have a title"],
  },
  session: {
    currentUser: {
      id: 12
    }
  },
  current_track: {
    id: 124
    progress: 0.92
  },
  upload: {
    active: true/false,
    progress: 0.5
  },
  search_results: [{type: user, id: 2345}, {type: "song", id: 1256}],
  charts_results_ids: [0,1,2,55,98,66,77...]
}
````