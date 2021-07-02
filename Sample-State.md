```javascript
{
    entities: {
        users: {
          1: {
             id: 1,
             email: "ali@fakeemail.com",
             fname: "Ali",
             lname: "Ahmed",
             joined: "July 2021"
          },
          2: {
             id: 2,
             email: "justin@fakeemail.com",
             fname: "Justin",
             lname: "Academy",
             joined: "July 2021"
          }
        },
        locations: {
          1: {
             id: 1,
             title: "Trekking Bear Mountain",
             desc: "Hiking bear mountain with a professional hiker",
             longitude: 'long_coords',
             latitude: 'lat_coords',
             images: ["pic1", "pic2", ...],
             host_id: 2
          },
          2: {
             id: 2,
             email: "justin@fakeemail.com",
             fname: "Justin",
             lname: "Academy",
             joined: "July 2021"
          }
        },
        reviews: {
          1: {
             id: 1,
             title: "Great Trip!",
             body: "I really enjoyed the trip",
             location_id: 1,
             user_id: 1
          },
          2: {
             id: 2,
             title: "Amazing Host!",
             body: "Host really made the trip fun and exciting",
             location_id: 1,
             user_id: 2
          }
        },
        ui: {
          loading: false,
          modal: "signup" //When the user is not logged in and tries to book a location
        },
        session: {
             currentUserID: 1,
        },
        errors: {
             login: ["Invalid Username or Password"],  
        }

        
}





```



