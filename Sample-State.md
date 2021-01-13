```
{
   entities: {
       users: {
             1: {
                email: "johndoe@darpaflix.com",
             }
        },
         profiles: {
             1: {
                 name: 'Jack',
                 imageId: 5,
                 likeList: "1,3"
             },
             2: {
                name: "Fred",
                imageId: 3,
                likeList: ""

             },
             3: {
                name: "Polar Bear",
                imageId: 5,
                likeList: "1,2"

             }

        },
         tvShows: {
             1: {
                title: "Supernatural",
                year: 2019,
                genre: "Horror",
                rating: "TV-14",
                cast: "Jensen Ackles,  Jared Padalecki, Jim Beaver"
             },
             2: {
                title: "The Twilight Zone",
                year: 1963,
                genre: "Sci-Fi",
                rating: "TV-14",
                cast: "Rod Serling"
             },
             3: {
                title: "Disenchantment",
                year: 2005,
                genre: "Fantasy",
                rating: "TV-14",
                cast: "Abbi Jacobson, Eric Andre, Nat Faxon"
             }
        },
         tvShowEpisode: {
             1: {
                 showId: 1,
                 episodeId: 2,
                 seasonId: 1,
                 name: "Episode 1"
             },
             2: {
                showId: 1,
                episodeId: 2,
                seasonId: 1,
                name: "Episode 1"
             }
        },
         movies: {
             1: {
                 title: "Enter the Dragon",
                 year: 1973,
                 genre: "Action & Adventure",
                 rating: "R",
                 cast: "Bruce Lee, John Saxon"
             },
             2: {
                title: "Goodfellas",
                year: 1990,
                genre: "Movies Based on Real Life",
                rating: "R",
                cast: "Robert De Niro, Ray Liotta, Joe Pesci"
             }
        }
    },
       ui: {
           loading: true/false,
           modal: true/false

      },
       errors: {
           login: ["Session Time Out/ Failed Authentication"],
           search: ["No Results Found"]

      },
       sessions: {
            currentUser: 42069
      }            
}
```