```javascript
{
  entities: {
    users : {
      1 : {
        id : 1,
        username : 'johndoe',
        followers : [3, 15, ...],
        following : [2, 12, 14, ...] 
      },
    },
    photos : {
      11 : {
        id : 11,
        image : '../id/photo-name.jpg', // use AWS
        title : 'Mesmerizing sunset',
        description : 'This sunset captures the profound beauty of mother nature',
        location : 'Montauk',
        createdAt : '01-11-22',
        userId : 24,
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
      14 : {
        id : 14,
        userId : 1,
        createdAt : '04-14-22',
        photoIds: [17, 55, 92, ...],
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
      'Incorrect username and/or password', 
      'Field cannot be blank',
      'Passwords do not match',
      'Invalid email address'
    ],
    photoForm : 
    [
      'Image too large, maximum size is 150MB', 
      'Required file type, supported files: .png, .jpg, .jpeg',
      'Field cannot be blank'
    ],
    featureMissing : 
    [
      'This feature is still in development, sorry!'
    ],
    membersOnly : 
    [
      'Join the 5000px community',
    ]
  },
  currentSession: { 
    user : 23 
  }
}
```