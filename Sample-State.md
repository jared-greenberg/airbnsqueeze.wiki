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
        9: {
          id: 9,
          ownerId: 1,
          address: "12 Mockingbird Lane",
          city: "Woodstock, NY",
          latitude: 42.039232,
          longitude: -74.132119,
          description: "Get off the grid and enjoy peace in nature.",
          capacity: 3
        }
        12: {
          id: 9,
          ownerId: 1,
          address: "14 Abbey Road",
          city: "Woodstock, NY",
          latitude: 42.044100,  
          longitude: -74.154460,
          description: "The perfect intimate weekend getaway.",
          capacity: 2
        }
      },
      bookings: {
        72: {
          id: 72,
          listingId: 1,
          renterId: 2,
          startDate: '2020-08-20',
          endDate: '2020-08-23',
          numGuests: 2
        }
      },
      reviews: {
        45: {
          id: 45,
          bookingId: 72, 
          body: "The place was kept sparkling clean upon arrival.",
          rating: 5
        }
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      signIn: ['The username/password you entered is incorrect.'],
      signUp: ['Your password must be at least 8 characters', 'Looks like you already have an account with us'],
      rating: ['You must give your review a rating.']
      
    },
    session: {
      currentUserId: 2
    }
  }
```
  

          
