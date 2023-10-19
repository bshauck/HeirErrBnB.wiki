```js
store = {

   {
     session: CD Spot user.spot, CD Review,
     spots:  // landing, details, CUD Spot
     reviews: // from all reviews for spot/user; CUD Review
   //  bookings: // TODO
     spotImages: // spotdetails only existing, CUD for Spot
   //  reviewImages: // TODO reviews spot/user; CUD for Review
   },
   
   /* session */ /*
  {
    user: current user || null
    id: // normalized user info
    {
     [userId]:
       { // partial from review reads
         id,
         firstName,
         lastName,

         // additional detail on login (passwords only in db)
         email,
         username,

         // additional detail w/ current spots/review/bookings
         spots: [spotIds,],
         reviews: [reviewIds,], // all reviews of user
         bookings: [bookingIds,], // TODO
         // spotQuery: [landingPageQueryParamString], // TODO
         // currentPage: 3 // last displayed page of info // TODO
       }
    }
  }
   
   /* spots */ 
   {
     id:
       {
         [spotId]:
           {
             id: 1,
             ownerId: 1,
             address: "123 Disney Lane",
             city: "San Francisco",
             state: "California",
             country: "United States",
             lat: 37.7645358,
             lng: -122.4730327,
             name: "App Academy",
             description: "Place where web developers are created",
             price: 123,
             previewUrl: "image.jpg",
             createdAt: "2021-11-19 20:39:36",
             updatedAt: "2021-11-19 20:39:36",
             numReviews: 4, // filled in with detailspot
             avgRating: 4.5, // filled in with detailspot

             // additional info; Details page gets images & reviews
             // reserve button gets bookings
             images: [spotImageIds,], // spotDetails
             reviews: [reviewIds,], // allSpotReviews
             // bookings: [bookingIds,], // perhaps only ids with future endDates
           },
       }
     // userQuery: { [userId]:[orderedSpotIdsBySomeInterestingCriteriaFromQuery], }
   }
   */

   /* reviews */ 
   {
     id: // from all reviews for spot/user; CUD Review; D Spot
       {
         [reviewId]:
           {
             id,
             userId,
             spotId,
             commentary, // renamed review column
             stars, // 1-5

             // additional details
             firstName; allUser/SpotReviews;
             images: [reviewImageIds,] // allSpot/UserReviews
           },
       }
     spotLatest: { [spotId]: [idsOrderedByDescUpdatedDate], } // allSpotReviews
   }
   

   /* bookings */ 
   {
     id:
       {
         [bookingId]:
           {
             id,
             userId,
             spotId,
             startDate,
             endDate,
             createdAt,
             updatedAt
           },
       }
     spot: { [spotId]: [idsOrderedBySpotAndAscFutureEndDatePerhaps], }
     user: { [userId]: [idsOrderedByUserAndAscFutureEndDatePerhaps], }
   }
   

/* spotImages */ 
{  // spotdetails only existing, CUD for Spot
  id:
    {
      [imageId]:
        {
          id,
          spotId,
          url
        }
    }
  spot:
    {
      [spotId]; [imageIds,]
    }
}


/* reviewImages */ 
{ 
  id:
    {
      [imageId]:
        {
          id,
          revoewId,
          url
        }
    }
  review:
    {
      [reviewId]; [imageIds,]
    }
  }
}

};
```
