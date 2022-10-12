{ 
  session: {
  user : {
    1 : { id: 1 , first name: 'Steph', last name: 'Davis', email: 'email.com', companyName: 'LaSportiva' }
  }, 
  reviews : {
    1: {
      id: 1,
      content: "I never thought I'd need this number 8 but boy it has come in handy!",
      user: 'steph',
      item_id: 87,
      rating: 5,
    }
  }, 
  collections : {
        collections: {
             5: { id: 5, name: 'Winter'} 
           }
         categories: {
              4 : {id: 4, name: 'Ski', parent_id: null, collection_id: 5}
           }

  },
  likes: {
    2 : { 
      id: 2
      user_id: 10,
      review_id: 10
    },
     5 : { 
      id: 5
      user_id: 11,
      review_id: 10
    }
  }, 
  items: {
    87 : {
      id : 87,
      name : 'Number-8 C4',
      description : "largest of C4s, useful in those OW cracks",
      price : '158.99',
      discount: "0.00",
      categoryIds: [ 1,3 ,5]
    },
      53 : {
      id : 53,
      name : 'Sender Ski Jacket',
      description : "The 'Sender' jacket will help you send so much harder, and keeep you dry.",
      price : '78.00',
      discount: "10.00",
      categoryIds: [ 1,3 ,5]
    }
  },
  cart: {
    items:{
       7 : {
          cartItemId: 7,
          id : 87,
          name : 'Number-8 C4',
          description : "largest of C4s, useful in those OW cracks",
          imageUrl: "aws.com",
          price : '158.99',
          discount: "0.00",
         }
    numItems: {
         numItems: 1,
         } 
  },
  results: {
   items: {
     1 : { id: 1, name: 'jacket' }
    }
   }, 
  ui : {
    modals : { 
      1 : {
      modalId : 1  
      visible: true
      }
    }
    }
  }
}