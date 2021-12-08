```bash
CS492/
├─ src/
│  ├── data
│  │   ├── movies
│  │   └── seats-kaist.json
│  ├── features
│  │   ├── Topbar.js [Sewon]
│  │   ├── movieTable 
│  │   │   ├── MovieRating.js [Sewon]
│  │   │   └── MovieTable.js [Sewon]
│  │   ├── dateTimeSeatTable
│  │   │   ├── components
│  │   │   │   ├── DateTable.js [Sewon]
│  │   │   │   ├── TimeTable.js [Sewon]
│  │   │   │   └── Seat.js [Jaehan]
│  │   │   └── DateTimeSeatTable.js
│  │   ├── PersonalInfo.js [Seokhwan]
│  │   └── FindReservation.js[Seokhwan]
│  ├── library
│  │    ├── CustomButton.js [Sewon]
│  │    └── Ticket.js [Sewon]
│  ├── api.js [Seokhwan]
│  ├── context.js [Seokhwan]
│  └── apolloSetup.js [Seokhwan]
│
└─ server/
   ├── graphql
   │   ├──typeDefs.js[Seokhwan]
   │   └──resolvers.js[Seokhwan]
   ├── models
   │   ├── hall.js [Chani]
   │   └── reservation.js [Kyeonghun]
   ├── routes
   │   ├── halls.js [Chani]
   │   └── reservations.js [Kyeonghun]
   ├── server.js [Kyeonghun]
   └── createData.js [Kyeonghun]
   
```