# INITIAL SAMPLE STATE



    {
      entities: {

        user: {
          id: 1,
          email: 'therealslimfroggy@protonmail.com',
          profileIds: [1,2]
        },

        profile: {
          1: {
            id: 1,
            userId: 1,
            watchListId: 4
            name: 'slim froggy'
          },
          2: {
            id: 2,
            userId: 1,
            watchListId: 3
            name: 'drunk slim froggy'
          }
        },

        video: {
          1: {
            id: 1,
            title: 'The Matrix'
            year: 1999,
            maturityRating: 'TV-MA',
            description: 'What even is real?'
            genreId: [1,2]
          },
          2: {
            id: 2,
            title: 'The Matrix Reloaded'
            year: 2003,
            maturityRating: 'TV-MA',
            description: 'What even is real, for real.'
            genreId: [1,2]
          }
        },

        genre: {
          1: {
            id: 1,
            name: 'sci-fi'
          },
          2: {
            id: 2,
            name: 'romance'
          }
        },

        ui: {
          loading: true/false
        },

        errors: {
          login: [
                "Incorrect username/password combination"
              ],
        },

        session: { currentUserId: 1, currentProfileId: 2}
      }
    }