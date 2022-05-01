```javascript
{
  entities: {
    users : {
      14 : {
        id : 14,
        profileId : 82,
        username : 'johndoe',
        avatar : "https://5000px.s3.amazonaws.com/avatar.jpg",
        photoIds: [17, 55, 92, ...],
        followers : [3, 15, ...],
        following : [2, 12, 14, ...] 
      },
    },
    photos : {
      11 : {
        id : 11,
        photoUrl : '../id/photo-name.jpg', // use AWS
        title : 'Mesmerizing sunset',
        description : 'This sunset captures the profound beauty of mother nature',
        location : 'Montauk',
        createdAt : '01-11-22',
        userId : 24,
        profileId : 43,
        likeIds : [11, 25, 42, ...],
        commentIds : [4, 8, 12, 55, ...],
      },
      allPhotos : [1, 2, 3, ...]
    },
    comments : {
      8 : {
        id : 8,
        body : 'Great job on the composition!',
        userId : 24,
        photoId : 21,
        createdAt : '02-20-22'
      },
      allComments : [1, 2, 3, ...]
    },
    profiles : {
      53 : {
        id : 53,
        userId : 13,
        first_name : "Jane",
        last_name : "Smith",
        gender : "Female",
        about : "Nature photographer with a passion for hiking",
        birthday : "2000-01-01",
        city : "Dobbs Ferry",
        country : "United States",
        cameras : "Cannon EOS 5DS",
        instagramUrl : "https://www.instagram.com/",
        websiteUrl : "https://www.jacobbenowitz.com",
        lenses : "EF 70-200mm f/4.0",
        cover : "https://my5000px.s3.amazonaws.com/nature.jpg",
        createdAt : '04-14-22'
      }, 
    }
  },
  ui : {
    guestMode : true/false, // logged_in?
    mobileUi : true/false, // media_query
    lazyLoadingAnimation : true/false, // gallery lazy-load
    loadingSpinner : true/false, // DOM loading
    modalOpen : true/false,
    uiError : true/false // catch any fatal errors
  },
  errors : {
    loginForm : 
    [
      'Incorrect username and/or password'
    ],
    photoForm : 
    [
      'Image too large, maximum size is 150MB'
    ],
    membersOnly : 
    [
      'Join the 5000px community',
    ]
  },
  currentSession: { 
    id: 23,
    profile: 31
  }
}
```