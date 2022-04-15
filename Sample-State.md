```javascript
{
  entities: {
    users : {
      1 : {
        id : 1,
        username : 'johndoe',
        photos : [8, 11, 32, 41, ...],
        followers : [3, 15, ...],
        following : [2, 12, 14, ...] 
      },
      allUsers : [1, 2, 3, ...] 
    },
    photos : {
      11 : {
        id : 11,
        image : '../id/photo-name.jpg', // use AWS
        title : 'Mesmerizing sunset',
        description : 'This sunset captures the profound beauty of mother nature',
        location : 'Montauk',
        createdAt : '01-11-22'
        userId : 24,
        likeIds : [11, 25, 42, ...],
        commentIds : [4, 8, 12, 55, ...],
      },
      allPhotos : [1, 2, 3, ...]
    },
    comments : {
      8 : {
        id : 8,
        body : 'Great job on the composition, but the edit...',
        userId : 24,
        photoId : 21,
        createdAt : '02-20-22'
      },
      allComments : [1, 2, 3, ...]
    },
    userProfiles : {
      14 : {
        id : 14,
        profile : 'profile1'
        user : 1,
        createdAt : '04-14-22'
      }, 
      allProfiles : [1, 2, 3, ...]
    },
    userPhotos : {
      15 : {
        id : 15,
        photo : 11,
        poster : 2,
      }
    },
    userFollows : {
      45 : {
        id : 45,
        follower : 3,
        followee : 1
      }
    },
    photoLikes : {
      32 : {
        id : 32,
        liker : 11,
        photo : 49
      }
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
      'Field cannot be blank'
      'Passwords do not match'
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