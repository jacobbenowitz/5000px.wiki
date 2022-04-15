```javascript
{
  entities: {
    users : {
      byId : {
        'userId1' : {
          id : 'userId1',
          username : 'applesauce'
        },
        'userId2' : {
          id : 'userId2',
          username : 'almond_butter'
        },
        ...
      },
      allUsers: ['userId1', ...] 
    },
    photos : {
      byId : {
        'photoId1' : {
          id : 'photoId1',
          url : '/app/uploads/id/.../photo-name.jpeg',
          title : 'Untitled',
          location : 'New York City',
          poster : 'userId1'
        },
        ...
      },
      allPhotos: ['photoId1', ...]
    },
    userProfiles : {
      byId : {
        'id1' : {
          id : 'id1',
          userId : 'userId1',
          profileId : 'profileId1'
        }, 
        ...
      },
      allProfiles : ['id1', ...]
    }
    userPhotos : {
      byId : {
        'id1' : {
          id : 'id1',
          userId : 'userId1',
          photoId : 'photoId1'
        }, 
        ...
      },
      allPhotos : ['id1', ...],
    }
    userFollows : {
      byId : {
        'followId1' : {
          id : 'followId1',
          followerId : 'userId1',
          followeeId : 'userId2'
        }, 
      ...
      },
      allFollows : ['followId1', ...]
    },
    photoLikes : {
      byId: {
        'likeId1' : {
          id : 'likeId1',
          likerId : 'userId2',
          photoId : 'photoId1'
        },
        ...
      },
      allLikes : ['likeId1', ...]
    },
  },
  ui : {
    guestMode : true/false,
    mobileUi : true/false
    lazyLoadingAnimation : true/false,
    loadingSpinner : true/false,
    modalOpen : true/false,
    uiError : true/false,
  }
  errors : {
    loginForm : [
      'Incorrect username and/or password', 
      'Field cannot be blank'
      'Passwords do not match'
      'Invalid email address'
      ],
    photoForm : [
      'Image too large, maximum size is 150MB', 
      'Required file type, supported files: .png, .jpg, .jpeg',
      'Field cannot be blank'
      ],
    featureMissing : [
      'This feature is still in development, sorry!'
      ]
    membersOnly : [
      'Join the 5000px community',
    ]
  },
  currentSession: { 
    user : 'userId1' 
  }
}
```