```js
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "Fancy chair",
        price: 20.00,
        description: "Handmade chair to last forever",
        sellerId: 3,
        imageUrl: http://imageurl.com/image1
      },
      2: {
        id: 2,
        title: "Beautiful home decor rug",
        price: 100.00,
        description: "Hand-woven",
        sellerId: 4,
        imageUrl: http://imageurl.com/image2
      }
    },
    users: {
      1: {
        id: 1,
        email: "example@domain.com",
        firstName: "Claudia",       
      },
      2: {
        id: 2,
        email: "email@gmail.com",
        firstName: "Jack",
      }
    },
    reviews: {
      1: {
        id: 1,
        content: "Comfortable and cozy chair",
        rating: 5,
        productId: 3,
        userId: 4
      },
      2: {
        id: 2,
        content: "Totally recommend this decor",
        rating: 4,
        productId: 3,
        userId: 4
      }
    },
    cartItems: {
      1: {
        id: 1,
        productId: 4,
        userId: 5,
        quantity: 2
      },
      2: {
        id: 2,
        productId: 5,
        userId: 1,
        quantity: 1
      }
    }
  },
  ui: {
    modal: true
  },
  errors: {
    session: ["Incorrect email/password combination"],
  },
  session: { id: 25 }
}
```
