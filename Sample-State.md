```javascript
{
  entities: {
    users : {
      byId : {
        'user1' : {
          id : 'user1',
          username : 'applesauce',
          profile : 'profile1'
          photos : [photo1, ...]
          followers : [user2, ...]
          following : [user3, ...]
        },
        ...
      },
      allUsers: ['user1', ...] 
    },
    photos : {
      byId : {
        'photo1' : {
          id : 'photo1',
          url : '/app/uploads/id/.../photo-name.jpeg', // correct path syntax?
          title : 'Untitled',
          description : '.......'
          location : 'New York City', // how to store? use API?
          poster : 'user1',
          likes : ['like1', ...]
        },
        ...
      },
      allPhotos: ['photo1', ...]
    },
    // do I need all join tables here?
    userProfiles : {
      byId : {
        'id1' : {
          id : 'id1',
          profile : 'profile1'
          user : 'user1',
        }, 
        ...
      },
      allProfiles : ['id1', ...]
    },
    userPhotos : {
      byId : {
        'id1' : {
          id : 'id1',
          photo : 'photo1'
          poster : 'user1',
        }, 
        ...
      },
      allPhotos : ['id1', ...],
    },
    userFollows : {
      byId : {
        'follow1' : {
          id : 'follow1',
          follower : 'user1',
          followee : 'user2'
        }, 
      ...
      },
      allFollows : ['follow1', ...]
    },
    photoLikes : {
      byId: {
        'like1' : {
          id : 'like1',
          liker : 'user2',
          photo : 'photo1'
        },
        ...
      },
      allLikes : ['like1', ...]
    }
  },
  ui : {
    guestMode : true/false,
    mobileUi : true/false,
    lazyLoadingAnimation : true/false,
    loadingSpinner : true/false,
    modalOpen : true/false,
    uiError : true/false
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
    user : 'user1' 
  }
}
```