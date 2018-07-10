```
{
  entities: {
    bookings: {
      5: {
        host_id: 52,
        traveler_id: 25,
        start_date: 05/19/2045,
        end_date: 07/04/2045
      },
     19: {
        host_id: 42,
        traveler_id: 76,
        start_date: 09/19/2045,
        end_date: 09/20/2045
      }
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
        education: "high school",
        review_ids: [1,5,87,456],
        traveling_reservation_ids: [4,7,45],
        hosting_reservation_ids: [78,435,4322]
      }
     },
     locations: {
       5: {
        id: 5,
        city: "Delhi",
        country: "India",
        latitude: 97.4325,
        longitude: -43.8693,
        image_url: "www.indiapictures.com",
        host_ids: [1,2,7,45,87,456,2424],
        traveler_ids: [54, 67, 420, 2225, 45235, 902935]
       },
       6: {
        id: 6,
        city: "Tel Aviv",
        country: "Israel",
        latitude: 47.4325,
        longitude: -43.8693,
        image_url: "www.israelpictures.com",
        host_ids: [5,9,11,55,87,456,23423],
        traveler_ids: [55, 89, 4240, 22425, 452435, 6902935]
       }
      }
  },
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