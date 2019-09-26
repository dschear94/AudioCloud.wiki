{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "Wish You Were Here",
        artist: "Pink Floyd",
        genres: ["Classic Rock", "Psych Rock", "Certified DSClassic"],
        moods: ["Chill", "Contemplative"],
        audioFile: "wywhpf.mp3",
        userId: 11,
      },
      2: {
        id: 2,
        title: "Michicant",
        artist: "Bon Iver",
        genres: ["Folk Rock", "Certified DSClassic"],
        moods: ["Chill", "Contemplative"],
        audioFile: "mbi.mp3",
        userId: 25
      },
      3: {
        id: 3,
        title: "One More Time",
        artist: "Daft Punk",
        genres: ["Pop", "Dance", "Certified DS Classic"]
        moods: ["Party", "Feel Good"],
        audioFile: "omtdp.mp3",
        userId: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "musiclvr123",
        uploadedTracks: [1, 3],
      },
      25: {
        id: 25,
        username: "technobangs57",
        uploadedTracks: [2],
      }
    },
    userComments: {
      10: {
        commenterId: 11,
        trackId: 1,
        commentId: 1
      },
      11: {
        commenterId: 25,
        trackId: 1,
        commentId: 2
      },
      12: {
        commenterId: 25,
        trackId: 3,
        commentId: 3
      },
    },
    comments: {
        1: {
            id: 1,
            body: "epic song!"
        },
        2: {
            id: 2,
            body: "what an inspiration."
        },
        3: {
            id: 3,
            body: "I sing this every morning in the shower! my dog seems to think it sounds great."
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}