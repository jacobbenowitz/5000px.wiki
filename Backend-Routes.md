# Backend Routes

### Table of Contents
- [Backend Routes](#backend-routes)
    - [Table of Contents](#table-of-contents)
  - [API Endpoints](#api-endpoints)
    - [**`users`**](#users)
    - [**`profiles`**](#profiles)
    - [**`session`**](#session)
    - [**`photos`**](#photos)
    - [**`likes`**](#likes)
    - [**`follows`**](#follows)
    - [**`comments`**](#comments)
  - [Static Route](#static-route)
    - [`/`](#)

<br>

## API Endpoints

### **`users`**

| request      | path             | details                 |
| :----------- | :--------------- | :---------------------- |
| **`GET`**    | `/api/users`     | gets all users          |
| **`POST`**   | `/api/users`     | adds a new user         |
| **`GET`**    | `/api/users/:id` | gets a specific user    |
| **`PATCH`**  | `/api/users/:id` | updates a specific user |
| **`DELETE`** | `/api/users/:id` | removes a specific user |


### **`profiles`**

| request      | path         | details                    |
| :----------- | :----------- | :------------------------- |
| **`GET`**    | `/api/p`     | gets all profiles          |
| **`POST`**   | `/api/p`     | adds a new profile         |
| **`GET`**    | `/api/p/:id` | gets a specific profile    |
| **`PATCH`**  | `/api/p/:id` | updates a specific profile |
| **`DELETE`** | `/api/p/:id` | removes a specific profile |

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

### **`comments`**

| request      | path                | details            |
| :----------- | :------------------ | :----------------- |
| **`GET`**    | `/api/comments`     | fetch all comments |
| **`POST`**   | `/api/comments`     | creates a comment  |
| **`GET`**    | `/api/comments/:id` | fetch a comment    |
| **`PATCH`**  | `/api/comments/:id` | edit a comment     |
| **`DELETE`** | `/api/comments/:id` | remove a comment   |

<br>

## Static Route

### `/` 

*Landing Page and Home Feed*gt

| request | path | controller                   | details        |
| :------ | :--- | :--------------------------- | :------------- |
| `GET`   | `/`  | `StaticPagesController#root` | hook into root |
