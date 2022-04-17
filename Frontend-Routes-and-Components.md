# Frontent Routes & Components

| path                        | component(s)                                                                                           |
| :-------------------------- | :----------------------------------------------------------------------------------------------------- |
| **`/`**                     | `LandingPage` (if no current user)                                                                     |
| **`/`**                     | `FeedIndex` (if user logged in)                                                                        |
| **`/signup`**               | `SessionForm`                                                                                          |
| **`/login`**                | `SessionForm`                                                                                          |
| **`/home`**                 | `PhotoIndex` <br> `FeaturedUsersGallery` > `FeaturedUserCard` <br> `PhotoGallery` > `PhotoGalleryItem` |
| **`/profiles/:userId`**     | `ProfileComponent` <br>  `PhotoGallery` > `PhotoGalleryItem`                                           |
| **`/photos/upload`**        | `UploadForm`                                                                                           |
| **`/photos/:photoId`**      | `SinglePhotoGallery` <br>  `PhotoDetails` <br> `CommentsIndex` > `CommentForm`                         |
| **`/photos/new`**           | `PhotoForm`                                                                                            |
| **`/photos/:photoId/edit`** | `PhotoForm`                                                                                            |