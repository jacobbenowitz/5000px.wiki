# Frontent Routes and Components

### Table of Contents
- [Frontent Routes and Components](#frontent-routes-and-components)
    - [Table of Contents](#table-of-contents)
  - [Component Hierarchy](#component-hierarchy)
  - [When Logged Out](#when-logged-out)
  - [When Logged In](#when-logged-in)
  - [Modals](#modals)

<br>

## Component Hierarchy
```
├── Root
│   ├── App
│   │   ├── MainNav
│   │   ├── ( MainComponent )
├── Footer
```

<br>

---

## When Logged Out
| path            | component(s)                 |
| :-------------- | :--------------------------- |
| **`/`**         | `LandingPage`                |
| **`/signup`**   | `SessionForm >  profileForm` |
| **`/login`**    | `SessionForm`                |
| **`/upcoming`** | `PhotoGrid > PhotoGridItem`  |
| **`/popular`**  | `PhotoGrid > PhotoGridItem`  |
| **`/editors`**  | `PhotoGrid > PhotoGridItem`  |

<br>

---

## When Logged In

| path                                         | component(s)                                                                                 |
| :------------------------------------------- | :------------------------------------------------------------------------------------------- |
| **`/`**                                      | `PhotoIndex` <br> `FeaturedUsersGallery > FeaturedUserCard` <br> `PhotoGrid > PhotoGridItem` |
| **`/profiles/:userId`**                      | `ProfileHeader` <br>  `PhotoGrid > PhotoGridItem`                                            |
| **`/profile/settings`**                      | `SessionForm` <br> `ProfileForm`                                                             |
| **`/profiles/:userId/galleries`**            | `ProfileHeader` <br>  `PhotoGalleryIndex > PhotoGalleryIndexItem`                            |
| **`/profiles/:userId/galleries/:galleryId`** | `GalleryHeader` <br>  `PhotoGrid > PhotoGridItem`                                            |
| **`/photos/upload`**                         | `UploadForm > PhotoDetailsForm`                                                              |
| **`/photos/:photoId`**                       | `SinglePhotoGrid` <br> `PhotoDetails` <br> `CommentsIndex > CommentForm`                     |
| **`/photos/:photoId/edit`**                  | `PhotoForm`                                                                                  |
| **`/upcoming`**                              | `PhotoGrid > PhotoGridItem`                                                                  |
| **`/popular`**                               | `PhotoGrid > PhotoGridItem`                                                                  |
| **`/editors`**                               | `PhotoGrid > PhotoGridItem`                                                                  |

<br>

---

## Modals

| name          | function                       |
| :------------ | :----------------------------- |
| **`error`**   | Display all errors             |
| **`upgrade`** | Upgrade membership             |
| **`welcome`** | Welcome new user, project info |