```js
  {
    entities: {
      users: {
        1: {
          id: 1,
          email: "johndoe@gmail.com",
          firstName: "John",
          lastName: "Doe"
        },
        2: {
          id: 2,
          email: "janesmith@gmail.com",
          firstName: "Jane",
          lastName: "Smith"
        }
      },
      listings: {
        1: {
          id: 1,
          ownerId: 2,
          city: "Ithaca, NY",
          latitude: 42.423619,
          longitude: -76.503692,
          title: "Zen House In Nature",
          description: "Get off the grid and enjoy peace in nature.",
          capacity: 2,
          photoURLs: [...],
          amenities: [1, 2, 3],
          price: 75
        },
        12: {
          id: 12,
          ownerId: 11,
          city: "Santa Cruz, CA",
          latitude: 36.953182,
          longitude: -122.038268,
          title: "Parked on the Beach",
          description: "Enjoy great views from right outside your tiny window",
          capacity: 4,
          photoURLs: [...],
          amenities: [7, 6, 3, 2, 4, 1],
          price: 165
        }
      },
      bookings: {
        61: {
          id: 61,
          listingId: 17,
          renterId: 1,
          startDate: '2018-04-14',
          endDate: '2018-04-17',
          hostName: "Lou",
          reviewId: 60
        }
      },
      reviews: {
        23: {
          id: 23,
          authorId: 13,
          authorName: "Tierra",
          bookingId: 23, 
          body: "The place was kept sparkling clean upon arrival.",
          rating: 4,
          updatedAt: '2018-12-19'
        }
      },
      amenities: {
        1: {
          id: 1,
          name: "Air conditioning",
          iconPath: "fas fa-snowflake"
        },
        5: {
          id: 5,
          name: "Solar Power",
          iconPath: "fas fa-sun"
        }
      }
    },
    ui: {
      modal: "login",
      query: {location: "Ithaca, NY", startDate: null, endDate: null, numGuests: 3}
    },
    errors: {
      session: {first_name: ["First name is required."], password: ["Password is required (minimum 8 characters)."] },
      booking: {start_date: ["You must choose a start and end date"], base: ["There is a booking conflict. Please try other dates."]}
    },
    session: {
      id: 2
    }
  }
```
  

          
