```
{
  entities: {
    bookings: {
      host_id: 52,
      traveler_id: 25,
      start_date: 05/19/2045,
      end_date: 07/04/2045,
    },
    reviews: {
      1: {
        id: 1,
        reviewer_id: 52,
        reviewee_id: 11
      },
      2: {
        id: 2,
        reviewer_id: 52,
        reviewee_id: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "aaron_aaroness",
        img_url: "http://maxpixel.freegreatpicture.com.jpg",
        home_location_id: 5,
        hosting: 'maybe',
        traveling: 'maybe',
        age: 25,
        bio: "I love waterfalls!",
        gender: "male",
        language(s): ["English", "Spanish", "learning Swahili"],
        education: "high school"
      }
     },
     locations: {
       5: {
        id: 5,
        city: "Delhi",
        country: "India",
        latitude: 97.4325,
        longitude: -43.8693,
        image_url: "www.indiapictures.com"
       },
       6: {
        id: 6,
        city: "Tel Aviv",
        country: "Israel",
        latitude: 47.4325,
        longitude: -43.8693,
        image_url: "www.israelpictures.com"
       }
      }
  },
  stock: {
    {
     welcome: 
        {
         id: 45,
         image_url: "www.hello.com"
         },
     help: {
          id: 12,
          image_url: www.howcanihelpyou.com
          }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUpForm: ["Sign Up body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```