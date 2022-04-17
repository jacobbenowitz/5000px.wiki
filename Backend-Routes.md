# Backend Routes

### Table of Contents
- [Backend Routes](#backend-routes)
    - [Table of Contents](#table-of-contents)
  - [API Endpoints](#api-endpoints)
    - [**`users`**](#users)
    - [**`session`**](#session)
    - [**`photos`**](#photos)
    - [**`likes`**](#likes)
    - [**`follows`**](#follows)
  - [Static Route](#static-route)
    - [`/`](#/)

<br>

## API Endpoints

### **`users`**

| request    | path         | details         |
| :--------- | :----------- | :-------------- |
| **`GET`**  | `/api/users` | gets all users  |
| **`POST`** | `/api/users` | adds a new user |

<br>

### **`session`**

| request      | path           | details     |
| :----------- | :------------- | :---------- |
| **`POST`**   | `/api/session` | login user  |
| **`DELETE`** | `/api/session` | logout user |

<br>

### **`photos`**

| request      | path              | details                                           |
| :----------- | :---------------- | :------------------------------------------------ |
| **`GET`**    | `/api/photos`     | fetch recent photos (filtered by `data`/`params`) |
| **`GET`**    | `/api/photos/:id` | fetch a photo                                     |
| **`POST`**   | `/api/photos`     | creates a photo                                   |
| **`PATCH`**  | `/api/photos/:id` | edit a photo                                      |
| **`DELETE`** | `/api/photos/:id` | remove a photo                                    |

<br>

### **`likes`**

| request  | path         | details                  |
| :------- | :----------- | :----------------------- |
| `POST`   | `/api/likes` | add a like to a photo    |
| `DELETE` | `/api/likes` | remove like from a photo |

<br>

### **`follows`**

| request  | path               | details         |
| :------- | :----------------- | :-------------- |
| `POST`   | `/api/follows`     | follow a user   |
| `DELETE` | `/api/follows/:id` | unfollow a user |

<br>

## Static Route

### `/` 

*Landing Page*

| request | path | controller                   | details        |
| ------- | ---- | :--------------------------- | -------------- |
| `GET`   | `/`  | `StaticPagesController#root` | hook into root |
