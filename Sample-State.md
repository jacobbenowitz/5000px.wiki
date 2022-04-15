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
  // all joins table relations
    userProfiles : {
      byId : {
        'id1' : {
          id : 'id1',
          userId : 'userId1',
          profileId : 'profileId1'
        }, 
        ...
        // consider adding allProfiles: ['id1', ...] for all joins
      },
      allProfiles : ['id1', ...]
    }
    userPhotos : {
      'photoId1' : {
        id : 'photoId1',
        userId : 'userId1',
        photoId : 'userId2'
      }, 
      ...
    userFollows : {
      'followId1' : {
        id : 'followId1',
        followerId : 'userId1',
        followeeId : 'userId2'
      }, 
      ...
    },
    photoLikes : {
      'likeId1' : {
        id : 'likeId1',
        likerId : 'userId2',
        photoId : 'photoId1'
      },
      ...
    },
  },
  ui : {
    loading : true/false,
    animation: true/false,
    modal: true/false
  }
  errors : {
    loginForm: [
      'Incorrect username and/or password.', 
      'Field cannot be blank'
      ],
    photoForm: [
      'Image too large, maximum size is 10MB', 
      'Required file type, supported files: .png, .jpg, .jpeg'
      ],
    featureMissing: [
      'This feature is still in development, sorry!'
      ]
  },
  currentSession: { 
    user : 'userId1' 
  }
}
```