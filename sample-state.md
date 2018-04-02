# Sample State
```{
  entities: {
     restaurants: {
         1: {
            id: 1, 
            name: "Pacific Catch",
            city: "San Francisco", 
            state: "CA",
            rating: "3", 
            img_url: 'image.com' 
            num_seats: "15",
            cuisine: "seafood"
          }
      },
      reservations: {
          1: {
             id: 1, 
             user_id: 1, 
             restaurant_id: 1, 
             date: "05/02/2018",
             time: "6:00PM"
             num_guests: 4, 
          }
       }
       reviews: {
           2: {
              id: 2, 
              author_id: 1, 
              restaurant_id: 1,
              body: "The food was OK. Great service.", 
              food: 3, 
              ambiance: 4, 
              service: 5, 
              value: 4, 
           }
        }
        favorites: {
            3: {
               id: 3, 
               user_id: 1, 
               restaurant_id: 1, 
            }
         }
      }

  ui: {
    loading: true/false 
  }

  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body can't be blank"],
    restaurantForm: ["Please fill in all required fields"]
  }
  
  session: {
     currentUser: {
         id: 1,
         email: brie@brie.com, 
         username: brie, 
         img_url: "image.com"
      }
   }
}
 
             