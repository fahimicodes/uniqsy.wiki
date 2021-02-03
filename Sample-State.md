```js
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "Fancy chair",
        price: 20.00,
        description: "Handmade chair to last forever",
        seller_id: 3
      },
      2: {
        id: 2,
        title: "Beautiful home decor",
        price: 20.00,
        description: "Handmade chair to last forever",
        seller_id: 4
      }
    },
    users: {
      1: {
        id: 1,
        email: "example@domain.com",
        first_name: "Claudia",       
      },
      2: {
        id: 2,
        email: "example2@domain.com",
        first_name: "Jack",
      }
    },
    reviews: {
      1: {
        id: 1,
        content: "Comfortable and cozy chair",
        rating: 5,
        product_id: 3,
        user_id: 4
      },
      2: {
        id: 1,
        content: "Totally recommend this decor",
        rating: 5,
        product_id: 3,
        user_id: 4
      }
    },
    carts: {
      1: {
        id: 1,
      },
      2: {
        id: 2,
      }
    },
    cart_items: {
      1: {
        id: 1,
        product_id: 4,
        cart_id: 5
      },
      2: {
        id: 2,
        product_id: 5,
        cart_id: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    reviewForm: ["Review content cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
