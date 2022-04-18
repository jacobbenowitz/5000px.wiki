# Frontent Routes and Components

### Table of Contents
- [Frontent Routes & Components](#frontent-routes--components)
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
| path            | component(s)                      |
| :-------------- | :-------------------------------- |
| **`/`**         | `LandingPage`                     |
| **`/signup`**   | `SessionForm >  profileForm`      |
| **`/upcoming`** | `PhotoGallery > PhotoGalleryItem` |
| **`/popular`**  | `PhotoGallery > PhotoGalleryItem` |
| **`/editors`**  | `PhotoGallery > PhotoGalleryItem` |

<br>

---

## When Logged In

| path                        | component(s)                                                                                       |
| :-------------------------- | :------------------------------------------------------------------------------------------------- |
| **`/`**                     | `PhotoIndex` <br> `FeaturedUsersGallery > FeaturedUserCard` <br> `PhotoGallery > PhotoGalleryItem` |
| **`/login`**                | `SessionForm`                                                                                      |
| **`/profiles/:userId`**     | `ProfileComponent` <br>  `PhotoGallery > PhotoGalleryItem`                                         |
| **`/profile/settings`**     | `SessionForm` > `profileForm`                                                                      |
| **`/photos/upload`**        | `UploadForm`                                                                                       |
| **`/photos/:photoId`**      | `SinglePhotoGallery` <br>  `PhotoDetails` <br> `CommentsIndex > CommentForm`                       |
| **`/photos/new`**           | `PhotoForm`                                                                                        |
| **`/photos/:photoId/edit`** | `PhotoForm`                                                                                        |
| **`/upcoming`**             | `PhotoGallery > PhotoGalleryItem`                                                                  |
| **`/popular`**              | `PhotoGallery > PhotoGalleryItem`                                                                  |
| **`/editors`**              | `PhotoGallery > PhotoGalleryItem`                                                                  |

<br>

---

## Modals

| name          | function                       |
| :------------ | :----------------------------- |
| **`error`**   | Display all errors             |
| **`upgrade`** | Upgrade membership             |
| **`welcome`** | Welcome new user, project info |