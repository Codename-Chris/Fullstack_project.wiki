{
  entities: {
     users: {
      1: {
        id: 1,
        username: "BettyWhite",
        email: "BdubsOG@aol.com",
        review_count: 3,
      },
      2: {
        id: 2,
        username: "Codename_chris",
        email: "whosmans@gmail.com",
        review_count: 2,
      },
      3: {
        id: 3,
        username: "sh4k3Nb4k3",
        email: "mastershake13@yahoo.com",
        review_count: 1,
      },
    },
    reviews: {
      1: {
        id: 1,
        review: "Lowkey my favorite spot when I get those late night munchies",
        author_id: 1,
        business_id: 3,
        rating: 5
      },
      2: {
        id: 2,
        review: "Some of the best NY pizza you can find around these streets.",
        author_id: 2,
        business_id: 2,
        rating: 4.5
      },
      3: {
        id: 3,
        review: "Overrated and Overpriced, would not recommend!",
        author_id: 3,
        business_id: 1,
        rating: 2.5
    },
  },
   businesses: {
      1: {
        id: 1,
        name: "Ice C.R.E.A.M",
        rating: 3.5,
        category: "Dessert",
        address: "35-01 Cherry St, New York, NY 11358",
        phone_number: "(718)123-4567",
        website: "www.icecreamruleseverythingaroundme.com",
        reviews_count: 3
      },
      2: {
        id: 2,
        name: "Wise Guys Pizza",
        rating: 4.5,
        category: "Italian/Pizza",
        address: "123 Pizza Ave, New York, NY 11007",
        phone_number: "(718)313-1991",
        website: "www.wiseguyspizza.com",
        reviews_count: 13
      },
    },
    ui: {
      loading: true/false
         },
  errors: {
    session: ["Email/Password is not valid! "],
    reviewForm: ["Review / Rating cannot be blank!"],
  },
  session: { currentUserId: 13 }
}