## Store Shape:

```js
store = {
     products: {
          [productId]:{
               productData
          },
     userProducts: {
          [userId]:{
              productData
          },
     singleProduct: {
          productData,
          productImages: [imagesData],
          seller:{
               sellerData,
          },
       },
    },


     reviews: {
          userReviews:{
                   Reviews:{[
                      reviewData,
                            ]
                      Product: {
                          productData
                               } 
                            ],
                    User:{
                          userData,
                         },
                       },
          productReviews:{
                   Reviews:[
                      reviewData,
                      user:  {
                             userData,
                             },           
                           ],    
                        },
              }
     session:{
          user:{
               [userId]:{
                    userData,
               },
          },
      },

     shoppingCart:{
          user:{
               [productId]:{
                    productData,
                    productImages: [imageData],
                    }
           seller:{
               sellerData
           },
      },

     favorites: {
          user: {
            userData
          },
          userFavorites: {
            [productId]: {
               productData
               seller: { sellerUserData }
            }
          }
     }