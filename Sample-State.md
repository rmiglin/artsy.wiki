```
{
  entities: {
    product listing: {
      1: {
        id: 1,
        product_name: "handwoven 11ft X 8 ft rug",
        seller_id: 30,
        cart_id: 20,
        product_pic: "./images/rug1.jpg",
        price: 300,
        description: "this beautiful rug woven with 164 count thread will look good in any living space", 
        commentsIds: [27, 68],
      },
      2: {
        id: 2,
        product_name: "8in diameter clay planting pot",
        seller_id: 30,
        cart_id: 40,
        product_pic: "./images/claypot.jpg",
        price: 45,
        description: "kiln glazed 8in clay pot for plants and decor", 
        commentsIds: [],
      },
      3: {
        id: 3,
        product_name: "set of rubber pencil toppers",
        seller_id: 20,
        cart_id: 40,
        product_pic: "./images/rug1.jpg",
        price: 10,
        description: "these zany rubbers go great on any #2 pencil", 
        commentsIds: [14, 71],
      },
    },
    users: {
      20: {
        id: 20,
        username: "crafty_karen",
        cartId: 20,
        sellingProductsId: [3],
        authoredComments: [27],       
      },
      30: {
        id: 30,
        username: "rogue_warrior7",
        cartId: 30,
        sellingProductsId: [1, 2],
        authoredComments: [14],   
      },
      40: {
        id: 40,
        username: "john_the_blonder",
        cartId: 40,
        sellingProductsId: [],
        authoredComments: [68, 71],   
      },
    },
    shopping cart: {
      20: {
        id: 20,
        shopper_id: 20,
        total: 300,
        productsCarted: [1],       
      },
      30: {
        id: 30,
        shopper_id: 20,
        total: 0,
        productsCarted: [],
      },
      40: {
        id: 40,
        shopper_id: 40,
        total: 55,
        productsCarted: [2, 3],
      },
    },
    comments/reviews: {
      14: {
        id: 14,
        author_id: 30,
        product_id: 3,
        comment: "these pencil toppers fit even on my mechanical pencils! Loved them.",
        review: 5,     
      },
      27: {
        id: 27,
        author_id: 20,
        product_id: 1,
        comment: "this rug help up well for a month but then started to show signs of fraying at the edges",
        review: 4, 
      },
      68: {
        id: 68,
        author_id: 40,
        product_id: 1,
        comment: ,
        review: , 
      },
      71: {
        id: 71,
        author_id: 40,
        product_id: 3,
        comment: ,
        review: , 
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}