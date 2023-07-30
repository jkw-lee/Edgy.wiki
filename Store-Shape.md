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
          [reviewId]:{
               reviewData,
               user:{
                    userData,
               },
               Product: {
               productData
           },
          },
         productReviews:{
          [reviewId]:{
               reviewData,
               user:{
                    userData,
               },             
          },    
     },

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

     favorites:{
          user:{
               [productId]:{
                    productData,
                    productImages: [imageData],
                    }
          },
     }