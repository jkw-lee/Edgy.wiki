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
          [reviewId]:{
               reviewData,
               user:{
                    userData,
               },
               reviewImages: [imageData],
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